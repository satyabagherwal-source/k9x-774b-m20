# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: crawlseo-crawlseo-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "crawlseo-crawlseo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T23:10:14.406Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crawlseo-crawlseo-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crawlseo-crawlseo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T23:10:14.406Z`  
> **Learning ID**: `LEARN-EVO-crawlseo-crawlseo-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: J (Search & Distribution Intelligence), A (Human & Need Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), C (Market & Business Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from crawlseo-crawlseo-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/crawlseo-crawlseo-learnings.md`  
> **Source**: github ([https://github.com/crawlseo/crawlseo](https://github.com/crawlseo/crawlseo))  
> **Source Version**: `23cd92a3`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T23:09:16.217Z  
> **Learning ID**: `learn-github-crawlseo-crawlseo`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): crawlseo/crawlseo

> **Canonical Artifact**: `07_PROJECT_LEARNING/crawlseo-crawlseo-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/crawlseo/crawlseo](https://github.com/crawlseo/crawlseo))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-14T23:09:16.211Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `crawlseo/crawlseo`
- **Description**: Open-source SEO monitoring. GSC + Site Crawler + Core Web Vitals in one dashboard.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md, Dockerfile
- **Stars / Engagement**: 740 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `app/api/user/webhook/route.ts`
```
import { auth } from "@/lib/auth";
import { db } from "@/lib/db";
import { getWebhook, removeWebhook, saveWebhook } from "@/lib/user-settings";
import { assertWebhookTarget, InvalidWebhookUrlError, parseWebhookUrl } from "@/lib/webhooks/address";
import { webhooksEnabled } from "@/lib/webhooks/config";
import { checkSecret } from "@/lib/webhooks/deliver";
import { webhookStatus } from "@/lib/webhooks/status";

/*
 * The signed-in user's alert webhook: GET its status, PUT a URL and secret
 * (the secret may be left out to keep the saved one), DELETE it.
 */

export async function GET() {
  const session = await auth();
  if (!session?.user?.id) return Response.json({ error: "Unauthorized" }, { status: 401 });
  return Response.json(await webhookStatus(db, session.user.id));
}

export async function PUT(req: Request) {
  const session = await auth();
  const userId = session?.user?.id;
  if (!userId) return Response.json({ error: "Unauthorized" }, { status: 401 });
  if (!webhooksEnabled()) {
    return Response.json({ error: "Alert webhooks are turned off on this server." }, { status: 403 });
  }

  const body = (await req.json().catch(() => null)) as { url?: unknown; secret?: unknown } | null;
  let url: URL;
  try {
    url = parseWebhookUrl(body?.url);
    await assertWebhookTarget(url);
  } catch (err) {
    if (err instanceof InvalidWebhookUrlError) return Response.json({ error: err.message, field: "url" }, { status: 400 });
    throw err;
  }

  const keepSecret = body?.secret === undefined || body.secret === "";
  const saved = keepSecret ? await getWebhook(db, userId) : null;
  const secret = keepSecret ? saved?.secret : undefined;
  const checked = secret ? { secret } : checkSecret(body?.secret);
  if ("error" in checked) return Response.json({ error: checked.error, field: "secret" }, { status: 400 });

  await saveWebhook(db, userId, { url: url.toString(), secret: checked.secret });
  return Response.json(await webhookStatus(db, userId));
}

export async function DELETE() {
  const session = await auth();
  if (!session?.user?.id) return Response.json({ error: "Unauthorized" }, { status: 401 });
  await removeWebhook(db, session.user.id);
  return Response.json(await webhookStatus(db, session.user.id));
}

```

### Core Architecture Module: `components/icons/webhook.tsx`
```
import { Icon, type IconProps } from "./icon";

/** IconMCP "webhook". */
export function WebhookIcon(props: IconProps) {
  return (
    <Icon {...props}>
      <g>
        <circle cx="8" cy="3.75" r="1.75" />
        <circle cx="12.375" cy="11.25" r="1.75" />
        <circle cx="3.625" cy="11.25" r="1.75" />
        <path d="M9.724 3.919 A5 5 0 0 1 13.041 9.637" />
        <path d="M11.375 12.625 A5 5 0 0 1 4.665 12.647" />
        <path d="M2.958 9.653 A5 5 0 0 1 6.27 3.923" />
      </g>
    </Icon>
  );
}

```

### Core Architecture Module: `components/settings/webhook-section.tsx`
```
"use client";

import { useId, useState } from "react";
import { CircleCheckIcon, LoaderCircleIcon, WebhookIcon } from "@/components/icons";
import { Button } from "@/components/ui/button";
import { formatDay } from "@/lib/format";
import type { LastDelivery, WebhookStatus } from "@/lib/webhooks/status";

const FORM_MAX_WIDTH = "max-w-[560px]";
const INPUT_CLASS =
  "w-full rounded-lg border border-input bg-background px-3 py-2 text-sm text-foreground focus:border-brand-500 focus:bg-bg focus:outline-none aria-invalid:border-danger";

/** The latest delivery in one line. */
export function deliveryLine(d: LastDelivery): { ok: boolean; text: string } {
  const at = formatDay(d.at, { year: true, time: true });
  const http = d.httpStatus ? ` (HTTP ${d.httpStatus})` : "";
  switch (d.status) {
    case "delivered":
      return { ok: true, text: `Last delivery: delivered${http}, ${at}.` };
    case "queued":
    case "running":
      return { ok: true, text: "Last delivery: sending now." };
    case "retrying":
      return {
        ok: false,
        text: `Last delivery: attempt ${d.attempts} failed${d.error ? `: ${d.error}` : "."} Next attempt ${formatDay(d.nextAttemptAt ?? d.at, { time: true })}.`,
      };
    case "failed":
      return { ok: false, text: `Last delivery failed after ${d.attempts} attempt(s), ${at}${d.error ? `: ${d.error}` : "."}` };
  }
}

/** A random secret for the form: 32 bytes as hex. */
function randomSecret(): string {
  const bytes = new Uint8Array(32);
  crypto.getRandomValues(bytes);
  return Array.from(bytes, (b) => b.toString(16).padStart(2, "0")).join("");
}

/**
 * Settings > Alert webhook: one URL per account that gets a signed JSON POST
 * whenever alerts fire. Test sends a test event with the values in the form.
 */
export function WebhookSection({ initial }: { initial: WebhookStatus }) {
  const id = useId();
  const [status, setStatus] = useState(initial);
  const [url, setUrl] = useState(initial.url ?? "");
  const [secret, setSecret] = useState("");
  // Only a secret made with Generate is shown, so it can be copied to the receiver. A typed one stays hidden.
  const [generated, setGenerated] = useState(false);
  const [invalid, setInvalid] = useState<"url" | "secret" | null>(null);
  const [busy, setBusy] = useState<"save" | "test" | "remove" | null>(null);
  const [message, setMessage] = useState<{ ok: boolean; text: string } | null>(null);
  const configured = status.url !== null;

  if (!status.enabled) {
    return (
      <div className="panel p-5 text-[13px] leading-5 text-text">
        Alert webhooks are turned off on this server (<code className="font-data">ALERT_WEBHOOKS_ENABLED=false</code>).
      </div>
    );
  }

  async function call(kind: "save" | "test" | "remove") {
    setBusy(kind);
    setMessage(null);
    setInvalid(null);
    try {
      const res = await fetch(kind === "test" ? "/api/user/webhook/test" : "/api/user/webhook", {
        method: kind === "test" ? "POST" : kind === "save" ? "PUT" : "DELETE",
        headers: { "Content-Type": "application/json" },
        body: kind === "remove" ? undefined : JSON.stringify({ url, secret }),
      });
      const data = await res.json().catch(() => ({}));
      if (!res.ok) {
        setInvalid(data.field === "url" || data.field === "secret" ? data.field : null);
        setMessage({ ok: false, text: data.error || "That did not work. Try again." });
        return;
      }
      if (kind === "test") {
        setMessage(
          data.ok
            ? { ok: true, text: `Test delivered: the webhook answered HTTP ${data.status}.` }
            : { ok: false, text: data.error || "The test was not delivered." }
        );
        return;
      }
      const next = data as WebhookStatus;
      setStatus(next);
      setUrl(next.url ?? "");
      setSecret("");
      setGenerated(false);
      setMessage({ ok: true, text: kind === "save" ? "Webhook saved. Fired alerts are sent to it." : "Webhook removed." });
    } catch {
      setMessage({ ok: false, text: "That did not work. Try again." });
    } finally {
      setBusy(null);
    }
  }

  const last = status.lastDelivery ? deliveryLine(status.lastDelivery) : null;

  return (
    <form
      noValidate
      className="panel p-5"
      onSubmit={(e) => {
        e.preventDefault();
        void call("save");
      }}
    >
      <div className="flex items-start gap-3.5">
        <span className="flex size-9 shrink-0 items-center justify-center rounded-md border border-border bg-bg-soft text-text-strong">
          <WebhookIcon aria-hidden />
        </span>
        <div className={`min-w-0 flex-1 space-y-3 ${FORM_MAX_WIDTH}`}>
          <p className="text-[13px] leading-5 text-muted-foreground">
            When alerts fire, crawlseo sends a JSON POST to this URL, signed with your secret in the{" "}
            <code className="font-data">X-Crawlseo-Signature</code> header.
            {status.serverless
              ? " A failed delivery is retried after 2, 10 and 30 seconds, then at the next cron run."
              : " A failed delivery is retried after 1, 5, 25 and 60 minutes."}
            {status.allowPrivate
              ? " This server also allows addresses on private networks."
              : " Only public addresses are allowed."}
          </p>
          <div>
            <label htmlFor={`${id}-url`} className="mb-1 block text-xs font-medium text-muted-foreground">
              Webhook URL
            </label>
            <input
              id={`${id}-url`}
              name="url"
              type="url"
              inputMode="url"
              autoComplete="off"
              spellCheck={false}
              placeholder="https://hooks.example.com/crawlseo"
              value={url}
              aria-invalid={invalid === "url" || undefined}
              onChange={(e) => {
                setUrl(e.target.value);
                setInvalid(null);
              }}
              className={INPUT_CLASS}
            />
          </div>
          <div>
            <label htmlFor={`${id}-secret`} className="mb-1 block text-xs font-medium text-muted-foreground">
              Signing secret
            </label>
            <div className="flex gap-2">
              <input
                id={`${id}-secret`}
                name="secret"
                type="password"
                autoComplete="new-password"
                spellCheck={false}
                placeholder={configured ? "Saved. Leave empty to keep it" : "At least 16 characters"}
                value={secret}
                aria-invalid={invalid === "secret" || undefined}
                aria-describedby={`${id}-secret-help`}
                onChange={(e) => {
                  setSecret(e.target.value);
                  setGenerated(false);
                  setInvalid(null);
                }}
                className={INPUT_CLASS}
              />
              <Button
                type="button"
                size="sm"
                variant="secondary"
                className="shrink-0 self-center"
                onClick={() => {
                  setSecret(randomSecret());
                  setGenerated(true);
                  setInvalid(null);
                }}
              >
                Generate
              </Button>
            </div>
            <p id={`${id}-secret-help`} className="mt-1.5 text-xs leading-[18px] text-muted-foreground">
              Your receiver checks the signature with this secret. It is stored encrypted and never shown again; copy it
              before you save.
            </p>
            {generated && secret && (
              <p className="mt-1 font-data text-xs break-all text-text">
                <span className="sr-only">Generated secret: </span>
                {secret}
              </p>
            )}
          </div>

          {message && (
            <p
              role={message.ok ? "status" : "alert"}
              className={message.ok ? "flex items-center gap-1.5 text-xs text-success" : "text-xs text-danger"}
            >
              {message.ok && <CircleCheckIcon className="shrink-0" aria-hidden />}
              {message.text}
            </p>
          )}
          {last && !message && <p className={last.ok ? "text-xs text-muted-foreground" : "text-xs text-danger"}>{last.text}</p>}

          <div className="flex flex-wrap items-center gap-2 pt-1">
            <Button type="submit" size="sm" disabled={busy !== null}>
              {busy === "save" && <LoaderCircleIcon className="animate-spin" aria-hidden />}
              {configured ? "Save changes" : "Save webhook"}
            </Button>
            <Button type="button" size="sm" variant="secondary" disabled={busy !== null} onClick={() => void call("test")}>
              {busy === "test" && <LoaderCircleIcon className="animate-spin" aria-hidden />}
              Send test
            </Button>
            {configured && (
              <Button type="button" size="sm" variant="secondary" disabled={busy !== null} onClick={() => void call("remove")}>
                {busy === "remove" && <LoaderCircleIcon className="animate-spin" aria-hidden />}
                Remove
              </Button>
            )}
          </div>
        </div>
      </div>
    </form>
  );
}

```

### Core Architecture Module: `components/ui/empty-state.tsx`
```
import Link from "next/link";
import { CircleDashedIcon, type IconComponent } from "@/components/icons";
import { cn } from "@/lib/utils";
import { buttonVariants } from "@/components/ui/button";

/** Static files in public/illustrations/empty/; kept out of the JS bundle on purpose. */
export const EMPTY_ILLUSTRATION_DIR = "/illustrations/empty";

/** A bare name ("empty-sites" or "empty-sites.svg") resolves to the illustration folder; a path starting with "/" is used as is. */
export function illustrationSrc(illustration: string): string {
  if (illustration.startsWith("/")) return illustration;
  return `${EMPTY_ILLUSTRATION_DIR}/${illustration.replace(/\.svg$/, "")}.svg`;
}

/**
 * The one empty state: an icon or illustration, a title, one sentence, and at
 * most one action. `compact` is the form inside a card or under a table.
 */
export function EmptyState({
  title,
  description,
  actionLabel,
  actionHref,
  action,
  icon: Icon = CircleDashedIcon,
  illustration,
  compact = false,
  className,
}: {
  title: string;
  description: React.ReactNode;
  actionLabel?: string;
  actionHref?: string;
  /** A control in place of the link, such as a button that opens a dialog. */
  action?: React.ReactNode;
  icon?: IconComponent;
  /** Illustration file name or path; replaces the icon when set. */
  illustration?: string;
  compact?: boolean;
  className?: string;
}) {
  return (
    <div
      className={cn(
        "flex flex-col items-center text-center",
        compact ? "px-4 py-8" : "rounded-xl border border-border bg-surface-panel px-6 py-14",
        className
      )}
    >
      {illustration && !compact ? (
        // A plain <img>: a decorative static SVG needs no next/image optimisation.
        // eslint-disable-next-line @next/next/no-img-element
        <img
          src={illustrationSrc(illustration)}
          alt=""
          aria-hidden
          width={160}
          height={116}
          loading="lazy"
          decoding="async"
          className="mb-4 h-[116px] w-40"
        />
      ) : (
        <Icon size={32} className="mb-4 text-muted-foreground" />
      )}
      <h3 className="text-section font-semibold text-text-strong">{title}</h3>
      <p className="mt-1 max-w-md text-small text-muted-foreground">{description}</p>
      {action ? (
        <div className="mt-5 flex justify-center">{action}</div>
      ) : (
        actionLabel &&
        actionHref && (
          <Link href={actionHref} className={cn(buttonVariants({ variant: "primary" }), "mt-5")}>
            {actionLabel}
          </Link>
        )
      )}
    </div>
  );
}

```

### Core Architecture Module: `lib/crawler/engine.ts`
```
import { createHash } from "crypto";
import type { LookupAddress } from "dns";
import { lookup } from "dns/promises";
import { BlockList, isIPv4, isIPv6, type LookupFunction } from "net";
import { Agent } from "undici";
import { db } from "@/lib/db";
import type { IssueSeverity, IssueType } from "@prisma/client";
import { REMEDIATION } from "./remediation";
import { countVisibleIssues } from "./issue-filter";
import { noindexSources } from "./noindex";
import { captureHeaderLines } from "./raw-headers";
import {
  LLMS_MAX_BYTES,
  classifyLlms,
  isNearDuplicate,
  llmsTxtIssues,
  type LlmsFile,
  type LlmsTxtReport,
} from "./llms-txt";
import { clampMaxPages } from "@/lib/jobs/policy";
import {
  CrawlDelayStopError,
  ROBOTS_MAX_BYTES,
  RobotsBlockedError,
  RobotsPolicy,
  type RobotsFetch,
  type RobotsReport,
  type SkipReason,
} from "./robots";

const BATCH_SIZE = 15;
const BATCH_DELAY_MS = 100;
const FETCH_TIMEOUT_MS = 12_000;
// How often a running crawl records progress at most (lastProgressAt, pagesFound).
// lib/crawler/lifecycle.ts treats a crawl that stops recording it as interrupted.
const PROGRESS_EVERY_MS = 5_000;
const MAX_REDIRECTS = 5;
const MAX_RESPONSE_BYTES = 10 * 1024 * 1024; // 10 MB
// A crawl stops after this many minutes (CRAWL_MAX_MINUTES overrides it).
// Mostly reached on sites that set a Crawl-delay.
const DEFAULT_CRAWL_MAX_MINUTES = 30;
export const USER_AGENT = "CrawlSEOBot/1.0 (+https://crawlseo.cloud/bot)";

/* ------------------------------------------------------------------ */
/*  Known managed-infrastructure path patterns                        */
/*  URLs matching these are expected to return non-200 status codes    */
/*  and should not be flagged as critical broken links.                */
/* ------------------------------------------------------------------ */

export type ManagedInfraPattern = {
  /** Path prefix matched with startsWith (e.g. "/cdn-cgi/") */
  pathPrefix: string;
  /** Optional regex tested against the pathname — takes precedence over pathPrefix when set */
  pathRegex?: RegExp;
  /** Human-readable provider name shown in the issue message */
  provider: string;
};

export const MANAGED_INFRA_PATTERNS: ManagedInfraPattern[] = [
  { pathPrefix: "/cdn-cgi/", provider: "Cloudflare" },
  // Add more CDN / managed-endpoint patterns here, e.g.:
  // { pathPrefix: "/.well-known/", provider: "Well-Known" },
  // { pathPrefix: "/_vercel/", provider: "Vercel" },
  // { pathPrefix: "/_next/", pathRegex: /^\/_next\//, provider: "Next.js" },
];

export function matchManagedInfra(url: string): ManagedInfraPattern | null {
  try {
    const { pathname } = new URL(url);
    for (const pattern of MANAGED_INFRA_PATTERNS) {
      if (pattern.pathRegex) {
        if (pattern.pathRegex.test(pathname)) return pattern;
      } else {
        if (pathname.startsWith(pattern.pathPrefix)) return pattern;
      }
    }
  } catch {
    // malformed URL — not a managed path
  }
  return null;
}

export type IssueInput = {
  url: string;
  type: IssueType;
  severity: IssueSeverity;
  message: string;
  details?: Record<string, unknown>;
};

type LinkInfo = {
  sourceUrl: string;
  targetUrl: string;
  anchorText: string | null;
  isInternal: boolean;
  isNofollow: boolean;
  statusCode: number | null;
};

export type PageSnapshot = {
  url: string;
  statusCode: number;
  redirectUrl: string | null;
  title: string | null;
  description: string | null;
  h1s: string[];
  canonical: string | null;
  robotsMeta: string | null;
  wordCount: number;
  contentScore: number;
  internalOutlinks: string[];
  externalOutlinks: string[];
  links: LinkInfo[];
  hasSchema: boolean;
  hreflangTags: { lang: string; href: string }[];
  imageCount: number;
  imagesMissingAlt: number;
  bytes: number;
  loadMs: number;
  contentHash: string;
  /** False when the page is noindex (meta robots or X-Robots-Tag, #105). */
  indexable: boolean;
  /** Where the noindex came from: "meta", "x-robots-tag" or both, comma-joined. */
  noindexSource: string | null;
  /** The X-Robots-Tag response header lines, as received, one per line. */
  xRobotsTag: string | null;
};

/* ------------------------------------------------------------------ */
/*  URL helpers                                                       */
/* ------------------------------------------------------------------ */

function normalizeUrl(raw: string, base: string): string | null {
  try {
    const u = new URL(raw, base);
    if (u.protocol !== "http:" && u.protocol !== "https:") return null;
    u.hash = "";
    if (u.pathname.length > 1 && u.pathname.endsWith("/")) {
      u.pathname = u.pathname.slice(0, -1);
    }
    return u.toString();
  } catch {
    return null;
  }
}

function isHttpUrl(raw: string): boolean {
  try {
    const { protocol } = new URL(raw);
    return protocol === "http:" || protocol === "https:";
  } catch {
    return false;
  }
}

function sameHost(a: string, b: string): boolean {
  try {
    return (
      new URL(a).hostname.replace(/^www\./, "") ===
      new URL(b).hostname.replace(/^www\./, "")
    );
  } catch {
    return false;
  }
}

function originOf(url: string): string {
  const u = new URL(url);
  return `${u.protocol}//${u.host}`;
}

/* ------------------------------------------------------------------ */
/*  SSRF protection                                                   */
/* ------------------------------------------------------------------ */

// Private, loopback, link-local, shared and reserved ranges. BlockList
// matches IPv6 subnets however the address is written ("::" vs "0:0:…:0",
// "64:ff9b::7f00:1" vs "64:ff9b::127.0.0.1"), which prefix strings cannot.
const PRIVATE_RANGES = new BlockList();
for (const [net, prefix] of [
  ["0.0.0.0", 8],
  ["10.0.0.0", 8],
  ["100.64.0.0", 10],    // shared address space (CGNAT)
  ["127.0.0.0", 8],
  ["169.254.0.0", 16],
  ["172.16.0.0", 12],
  ["192.0.0.0", 24],     // IETF protocol assignments
  ["192.0.2.0", 24],     // documentation (TEST-NET-1)
  ["192.168.0.0", 16],
  ["198.18.0.0", 15],    // benchmarking
  ["198.51.100.0", 24],  // documentation (TEST-NET-2)
  ["203.0.113.0", 24],   // documentation (TEST-NET-3)
  ["224.0.0.0", 4],      // multicast
  ["240.0.0.0", 4],      // reserved, incl. 255.255.255.255
] as const) {
  PRIVATE_RANGES.addSubnet(net, prefix, "ipv4");
}
for (const [net, prefix] of [
  ["::", 128],           // unspecified
  ["::1", 128],          // loopback
  ["::", 96],            // IPv4-compatible (deprecated), embeds an IPv4 address
  ["::ffff:0:0:0", 96],  // IPv4-translated (SIIT), embeds an IPv4 address
  ["64:ff9b::", 96],     // NAT64, embeds an IPv4 address
  ["64:ff9b:1::", 48],   // local-use NAT64, embeds an IPv4 address
  ["100::", 64],         // discard-only
  ["2001::", 32],        // Teredo, embeds IPv4 addresses
  ["2001:2::", 48],      // benchmarking
  ["2001:db8::", 32],    // documentation
  ["2002::", 16],        // 6to4, embeds an IPv4 address
  ["3fff::", 20],        // documentation
  ["fc00::", 7],         // unique local
  ["fe80::", 10],        // link-local
  ["fec0::", 10],        // site-local (deprecated)
  ["ff00::", 8],         // multicast
] as const) {
  PRIVATE_RANGES.addSubnet(net, prefix, "ipv6");
}

export function isPrivateIp(ip: string): boolean {
  // IPv4-mapped IPv6 (::ffff:x.x.x.x)
  const v4mapped = ip.match(/^::ffff:(\d+\.\d+\.\d+\.\d+)$/i);
  if (v4mapped) return isPrivateIp(v4mapped[1]);

  if (isIPv4(ip)) return PRIVATE_RANGES.check(ip, "ipv4");
  if (isIPv6(ip)) return PRIVATE_RANGES.check(ip, "ipv6");
  // Not an IP at all: refuse rather than guess.
  return true;
}

export class BlockedAddressError extends Error {
  constructor(readonly hostname: string) {
    super(`Blocked: ${hostname} resolves to private/reserved IP`);
  }
}

/** Which addresses a connection may not reach. The crawler's rule is isPrivateIp. */
export type AddressRule = (ip: string) => boolean;

/** Every address of a name, or a Blocked error if any of them is blocked. */
export async function checkedAddresses(hostname: string, blocked: AddressRule = isPrivateIp): Promise<LookupAddress[]> {
  const addresses = await lookup(hostname, { all: true });
  if (addresses.length === 0 || addresses.some((a) => blocked(a.address))) {
    throw new BlockedAddressError(hostname);
  }
  return addresses;
}

const publicAddresses = (hostname: string) => checkedAddresses(hostname);

/**
 * Pre-flight check with a clear error message. It applies the same rule as
 * pinnedLookup, so a name it accepts is not refused at connect time unless
 * its answer changed. It cannot stop DNS rebinding on its own (the connection
 * resolves the name again); pinnedLookup can.
 */
async function assertPublicUrl(url: string): Promise<void> {
  await publicAddresses(new URL(url).hostname);
}

/**
 * The `lookup` of every crawler connection. It resolves the name once, with
 * all its addresses, refuses the connection if any of them is private or
 * reserved, and hands the socket only the addresses it checked. The check and
 * the connection share one resolution, so a short-TTL record that answers a
 * public IP to the pre-flight check and a private one afterwards (DNS
 * rebinding) cannot reach an internal address. IP literals never get here:
 * they cannot rebind, and assertPublicUrl has already refused private ones.
 * `blocked` is the address rule: the crawler's is isPrivateIp, alert webhooks
 * have their own (lib/webhooks/address.ts).
 */
export function pinnedLookupWith(blocked: AddressRule): LookupFunction {
  return (hostname, options, callback) => {
    const family =
      options.family === 4 || options.family === "IPv4" ? 4
      : options.family === 6 || options.family === "IPv6" ? 6
      : 0;
    checkedAddresses(hostname, blocked)
      .then((addresses) => {
        const usable = family ? addresses.filter((a) => a.family === family) : addresses;
        if (usable.length === 0) {
          throw Object.as
```

### Core Architecture Module: `lib/crawler/lifecycle.ts`
```
import type { CrawlStatus, Prisma, PrismaClient } from "@prisma/client";

/*
 * Crawls run as jobs (lib/jobs): a crawl attempt creates its Crawl row and
 * links it to its job, and the job queue notices a process that died through
 * the job's heartbeat (lib/jobs/queue.ts recoverStaleJobs).
 *
 * Crawls from before the queue (v0.2.7 and older) have no job. If the process
 * that ran one died, nothing moves the row out of RUNNING (#57). The rules
 * below find such crawls and mark them FAILED; they never touch a crawl that
 * belongs to a job.
 */

/** Crawls that are not finished. */
export const ACTIVE_CRAWL_STATUSES: CrawlStatus[] = ["PENDING", "RUNNING"];

/**
 * The engine records progress at most every 5 s and at least once per batch of
 * fetches, per sitemap fetch, per chunk of results it stores and every 5 s of a
 * Crawl-delay wait. A request takes at most a 12 s timeout per redirect hop
 * (six hops at most) plus DNS lookups, so a live crawl goes quiet for well
 * under five minutes. Five minutes without progress means it is gone.
 */
export const STALE_AFTER_MS = 5 * 60_000;

/**
 * A crawl that started before this process did belonged to a process that is
 * gone, unless another live process runs it. Such a crawl still records
 * progress within a minute, so a minute of silence is enough here.
 */
export const RESTART_GRACE_MS = 60_000;

export const INTERRUPTED_MESSAGE =
  "Interrupted: the server restarted or the crawl stopped responding";

/** When this process started, not when this module loaded. */
export const PROCESS_STARTED_AT = new Date(Date.now() - process.uptime() * 1000);

type Db = Pick<PrismaClient, "crawl">;

/**
 * The crawl's last sign of life is before `t`. Rows from before lastProgressAt
 * existed fall back to startedAt.
 */
function quietSince(t: Date): Prisma.CrawlWhereInput {
  return {
    OR: [
      { lastProgressAt: { lt: t } },
      { lastProgressAt: null, startedAt: { lt: t } },
    ],
  };
}

/** PENDING or RUNNING crawls without a job whose process is gone. */
export function staleCrawlWhere(
  now: Date = new Date(),
  processStartedAt: Date = PROCESS_STARTED_AT
): Prisma.CrawlWhereInput {
  const ago = (ms: number) => new Date(now.getTime() - ms);
  return {
    status: { in: ACTIVE_CRAWL_STATUSES },
    // A crawl that belongs to a job is recovered through the job.
    jobs: { none: {} },
    OR: [
      quietSince(ago(STALE_AFTER_MS)),
      // Never started and never recorded progress: a PENDING row from before
      // lastProgressAt existed.
      { lastProgressAt: null, startedAt: null },
      { startedAt: { lt: processStartedAt }, ...quietSince(ago(RESTART_GRACE_MS)) },
    ],
  };
}

/** Marks stale crawls FAILED. Scope it to one site or crawl, or leave it open on startup. */
export async function recoverStaleCrawls(
  db: Db,
  opts: { siteId?: string; crawlId?: string; now?: Date; processStartedAt?: Date } = {}
): Promise<number> {
  const now = opts.now ?? new Date();
  const { count } = await db.crawl.updateMany({
    where: {
      ...(opts.siteId && { siteId: opts.siteId }),
      ...(opts.crawlId && { id: opts.crawlId }),
      ...staleCrawlWhere(now, opts.processStartedAt),
    },
    data: { status: "FAILED", finishedAt: now, error: INTERRUPTED_MESSAGE },
  });
  return count;
}

/**
 * On server start (web app and worker): every crawl without a job that this
 * process could not have started and that has gone quiet is marked FAILED.
 * Never throws, so a database that is down does not stop the server from
 * starting.
 */
export async function recoverCrawlsOnStartup(db: Db, log: (msg: string) => void = console.error) {
  try {
    const n = await recoverStaleCrawls(db);
    if (n > 0) log(`Marked ${n} interrupted crawl(s) as failed`);
  } catch (err) {
    log(`Stale crawl recovery failed: ${err instanceof Error ? err.message : String(err)}`);
  }
}

/**
 * Crawls this process is running, so they can be stopped (account deletion).
 * On globalThis like the Prisma client in lib/db.ts: a route handler and a
 * server action may load separate copies of this module.
 */
const crawlRegistry = globalThis as unknown as { crawlseoRunningCrawls?: Map<string, AbortController> };
const runningCrawls = (crawlRegistry.crawlseoRunningCrawls ??= new Map<string, AbortController>());

/** Registers a crawl this process runs. Returns the function that unregisters it. */
export function trackRunningCrawl(crawlId: string, controller: AbortController): () => void {
  runningCrawls.set(crawlId, controller);
  return () => {
    if (runningCrawls.get(crawlId) === controller) runningCrawls.delete(crawlId);
  };
}

/**
 * Stops the crawls with these ids that run in this process. A crawl another
 * process runs (the worker) stops at its next heartbeat once its job row is
 * gone, or fails at its next write once its crawl row is gone.
 */
export function stopCrawls(crawlIds: string[], reason = "Stopped"): number {
  let stopped = 0;
  for (const id of crawlIds) {
    const controller = runningCrawls.get(id);
    if (!controller) continue;
    controller.abort(new Error(reason));
    runningCrawls.delete(id);
    stopped++;
  }
  return stopped;
}

```

### Core Architecture Module: `lib/date-utils.ts`
```
import { addDays, GSC_LAG_DAYS, gscRange, lastCompleteGscDay, pacificToday } from "@/lib/google/gsc-date";

/*
 * Search Console date helpers. They all read the one GSC calendar in
 * lib/google/gsc-date.ts: today in Pacific time, math on day labels. Bing has
 * its own calendar and does not use these.
 */

export { GSC_LAG_DAYS };

/**
 * Format date to YYYY-MM-DD for Google APIs
 */
export function formatDateForAPI(date: Date): string {
  return date.toISOString().split("T")[0];
}

/**
 * The GSC day N days before Pacific today, YYYY-MM-DD.
 */
export function getDateDaysAgo(days: number): string {
  return addDays(pacificToday(), -days);
}

/**
 * Get date range for the last N days GSC has data for: exactly N dates, ending
 * at the last complete Google day. Period comparisons build the previous
 * period from this start, so ending any later would compare a short period
 * with a full one.
 */
export function getDateRange(days: number): { start: string; end: string } {
  return gscRange(days);
}

/**
 * Calculate percentage change between two values
 */
export function calculatePercentChange(
  current: number,
  previous: number
): number {
  if (previous === 0) return current > 0 ? 100 : 0;
  return Math.round(((current - previous) / previous) * 100 * 100) / 100;
}

/**
 * The last complete Google day (YYYY-MM-DD): Pacific today minus the lag.
 */
export function getDataLagDate(): string {
  return lastCompleteGscDay();
}

/**
 * Format large numbers with K/M suffix
 */
export function formatLargeNumber(num: number): string {
  if (num >= 1000000) {
    return (num / 1000000).toFixed(1) + "M";
  }
  if (num >= 1000) {
    return (num / 1000).toFixed(1) + "K";
  }
  return num.toString();
}

```

### Core Architecture Module: `lib/jobs/loop.ts`
```
import { hostname } from "os";
import type { PrismaClient } from "@prisma/client";
import { recoverStaleCrawls } from "@/lib/crawler/lifecycle";
import { APP_VERSION } from "@/lib/version";
import { jobTypes } from "./handlers";
import { claimJobs, recoverStaleJobs } from "./queue";
import { HEARTBEAT_EVERY_MS, type JobRunner } from "./runner";
import type { JobClass } from "./types";

/*
 * The polling loop of a process that runs jobs (inline mode in the app, or
 * the worker): claims due jobs up to the concurrency limit of each class,
 * recovers jobs of dead processes, and keeps a WorkerHeartbeat row so the app
 * can tell that something picks up queued jobs.
 */

export type JobLoopOptions = {
  mode: "inline" | "worker";
  longConcurrency: number;
  shortConcurrency: number;
  pollMs: number;
  staleMs: number;
  /** Runs on every recovery pass (the scheduler hooks in here). */
  onMaintenance?: () => Promise<void>;
  maintenanceEveryMs?: number;
  log?: (msg: string) => void;
};

const CLASSES: JobClass[] = ["LONG", "SHORT"];

/** Heartbeat rows of processes gone for this long are deleted. */
const HEARTBEAT_ROW_TTL_MS = 24 * 60 * 60_000;

export class JobLoop {
  private readonly startedAt = new Date();
  private readonly inflight = new Set<Promise<void>>();
  private readonly active: Record<JobClass, number> = { LONG: 0, SHORT: 0 };
  private timers: NodeJS.Timeout[] = [];
  private ticking: Promise<number> | null = null;
  private again = false;
  private stopping = false;

  constructor(
    private readonly db: PrismaClient,
    readonly runner: JobRunner,
    private readonly opts: JobLoopOptions
  ) {}

  private log(msg: string) {
    (this.opts.log ?? console.log)(`[jobs] ${msg}`);
  }

  private limit(cls: JobClass): number {
    return cls === "LONG" ? this.opts.longConcurrency : this.opts.shortConcurrency;
  }

  /** Starts polling. Recovery and the heartbeat row run right away. */
  start(): void {
    this.log(
      `${this.opts.mode} job processing started (${this.runner.workerId}; ` +
        `long ${this.opts.longConcurrency}, short ${this.opts.shortConcurrency})`
    );
    const every = (ms: number, fn: () => Promise<unknown>) => {
      const run = () => void fn().catch((err) => this.log(`${err instanceof Error ? err.message : String(err)}`));
      run();
      const t = setInterval(run, ms);
      t.unref?.();
      this.timers.push(t);
    };
    every(HEARTBEAT_EVERY_MS, () => this.writeHeartbeatRow());
    every(this.opts.maintenanceEveryMs ?? 60_000, () => this.maintenance());
    every(this.opts.pollMs, () => this.tick());
  }

  /** Claims right away instead of at the next poll (a job was just queued). */
  wake(): void {
    if (this.stopping) return;
    void this.tick().catch((err) => this.log(`claim failed: ${err instanceof Error ? err.message : String(err)}`));
  }

  /**
   * Claims due jobs up to the free slots of each class and starts them.
   * Returns how many started. Calls made while one runs are folded into one
   * more pass.
   */
  tick(): Promise<number> {
    if (this.ticking) {
      this.again = true;
      return this.ticking;
    }
    this.ticking = (async () => {
      let started = 0;
      do {
        this.again = false;
        started += await this.claimOnce();
      } while (this.again && !this.stopping);
      return started;
    })().finally(() => {
      this.ticking = null;
    });
    return this.ticking;
  }

  private async claimOnce(): Promise<number> {
    let started = 0;
    for (const cls of CLASSES) {
      if (this.stopping) break;
      const free = this.limit(cls) - this.active[cls];
      if (free < 1) continue;
      const jobs = await claimJobs(this.db, {
        workerId: this.runner.workerId,
        types: jobTypes(cls),
        limit: free,
      });
      for (const job of jobs) {
        started++;
        this.active[cls]++;
        const run = this.runner
          .execute(job)
          .then(() => undefined)
          .catch((err) => this.log(`${job.type} ${job.id} crashed: ${err instanceof Error ? err.message : String(err)}`))
          .finally(() => {
            this.active[cls]--;
            this.inflight.delete(run);
            // A slot is free, and a follow-up may have been queued.
            this.wake();
          });
        this.inflight.add(run);
      }
    }
    return started;
  }

  /** Recovers jobs and crawls of dead processes, then runs the maintenance hook. */
  async maintenance(now: Date = new Date()): Promise<void> {
    const { requeued, failed } = await recoverStaleJobs(this.db, { now, staleMs: this.opts.staleMs });
    if (requeued || failed) this.log(`recovered interrupted jobs: ${requeued} queued again, ${failed} failed`);
    await recoverStaleCrawls(this.db, { now });
    await this.db.workerHeartbeat.deleteMany({
      where: { lastSeenAt: { lt: new Date(now.getTime() - HEARTBEAT_ROW_TTL_MS) } },
    });
    await this.opts.onMaintenance?.();
    if (requeued) this.wake();
  }

  private async writeHeartbeatRow(now: Date = new Date()) {
    const id = this.runner.workerId;
    await this.db.workerHeartbeat.upsert({
      where: { id },
      create: {
        id,
        mode: this.opts.mode,
        hostname: hostname(),
        version: APP_VERSION,
        startedAt: this.startedAt,
        lastSeenAt: now,
      },
      update: { lastSeenAt: now },
    });
  }

  /** Runs every due job, and the ones they queue, until none is left (tests and one-off runs). */
  async drain(): Promise<void> {
    for (;;) {
      const started = await this.tick();
      if (started === 0 && this.inflight.size === 0) return;
      if (this.inflight.size > 0) await Promise.race(this.inflight);
    }
  }

  /** True once halt() or stop() ran: the loop claims nothing more. */
  get halted(): boolean {
    return this.stopping;
  }

  /**
   * Stops claiming: clears the timers and waits for a claim in progress, so
   * every job this process will ever hold is in the runner when it returns.
   * Running jobs are left alone.
   */
  async halt(): Promise<void> {
    this.stopping = true;
    for (const t of this.timers) clearInterval(t);
    this.timers = [];
    await this.ticking?.catch(() => 0);
  }

  /**
   * Graceful stop: claims nothing more, stops jobs that stop at once (crawls)
   * and puts them back in the queue, gives the others `graceMs` to finish,
   * then puts whatever still runs back in the queue.
   */
  async stop(graceMs: number): Promise<void> {
    if (this.stopping) return;
    await this.halt();

    this.runner.release((handler) => handler?.stopOnShutdown === true);
    const all = Promise.allSettled([...this.inflight]);
    const timedOut = await Promise.race([
      all.then(() => false),
      new Promise<boolean>((resolve) => setTimeout(() => resolve(true), graceMs).unref?.()),
    ]);
    if (timedOut) {
      const n = await this.runner.forceReleaseAll();
      this.log(`shutdown grace over: ${n} job(s) put back in the queue`);
    }
    await this.db.workerHeartbeat.deleteMany({ where: { id: this.runner.workerId } }).catch(() => {});
    this.log("job processing stopped");
  }
}

```

### Core Architecture Module: `lib/jobs/queue.ts`
```
import { Prisma, type Job, type PrismaClient } from "@prisma/client";
import { isServerless, queueConfig } from "./config";
import { getJobHandler } from "./handlers";
import { INTERRUPTED_JOB_MESSAGE, INTERRUPTED_RUN_AGAIN_MESSAGE, type JobSource } from "./types";

/*
 * The Postgres job queue. Every state change that a process makes to a job it
 * runs is fenced on (id, lockedBy, status RUNNING): once recovery gave the job
 * to someone else, the old process's writes change nothing.
 *
 *   QUEUED -> RUNNING -> SUCCEEDED
 *                    \-> QUEUED (retry with backoff, or released on shutdown)
 *                    \-> FAILED (permanent error, or out of attempts)
 */

type Db = PrismaClient;

/** Priority of jobs a person asked for: they run before scheduled ones. */
export const MANUAL_PRIORITY = 10;

/** One active (QUEUED or RUNNING) job per type and site. */
export function activeKeyFor(type: string, siteId: string): string {
  return `${type}:${siteId}`;
}

/**
 * A timestamp parameter for raw SQL. Prisma stores DateTime in `timestamp(3)`
 * columns as UTC; converting explicitly keeps comparisons right whatever the
 * database session's time zone is.
 */
function sqlTime(d: Date): Prisma.Sql {
  return Prisma.sql`(${d.toISOString()}::timestamptz AT TIME ZONE 'UTC')`;
}

export type EnqueueInput = {
  type: string;
  /** Every job belongs to a site, so deleting the site (or its owner) deletes its jobs. */
  siteId: string;
  source: JobSource;
  payload?: Prisma.InputJsonValue;
  priority?: number;
  runAt?: Date;
  /**
   * false: no one-active-job-per-type-and-site rule for this job, every call
   * queues one (an alert webhook delivery carries its own alerts, so it must
   * not fold into one already queued). Default true.
   */
  unique?: boolean;
};

/**
 * Queues a job, unless one of the same type for the same site is still QUEUED
 * or RUNNING: then that one is returned with `created: false`. With
 * `unique: false` a job is always queued.
 */
export async function enqueueJob(
  db: Db,
  input: EnqueueInput
): Promise<{ job: Job; created: boolean }> {
  const handler = getJobHandler(input.type);
  if (!handler) throw new Error(`Unknown job type: ${input.type}`);
  const activeKey = input.unique === false ? null : activeKeyFor(input.type, input.siteId);

  // INSERT ... ON CONFLICT DO NOTHING: the unique activeKey makes a second
  // active job of the same type for the site a no-op instead of an error. The
  // active job can finish between the insert and the lookup; then the next
  // insert goes through.
  for (let i = 0; i < 3; i++) {
    const [job] = await db.job.createManyAndReturn({
      data: [
        {
          type: input.type,
          siteId: input.siteId,
          source: input.source,
          payload: input.payload,
          priority: input.priority ?? 0,
          runAt: input.runAt ?? new Date(),
          maxAttempts: handler.maxAttempts,
          activeKey,
        },
      ],
      skipDuplicates: true,
    });
    if (job) return { job, created: true };
    if (!activeKey) throw new Error(`Could not queue ${input.type}: the insert returned no row`);
    const existing = await db.job.findUnique({ where: { activeKey } });
    if (existing) return { job: existing, created: false };
  }
  throw new Error(`Could not queue ${input.type}: the active job kept changing`);
}

const CLAIM_ORDER: Prisma.JobOrderByWithRelationInput[] = [
  { priority: "desc" },
  { runAt: "asc" },
  { createdAt: "asc" },
];

async function claim(
  db: Db,
  workerId: string,
  now: Date,
  pick: (tx: Prisma.TransactionClient) => Promise<{ id: string }[]>
): Promise<Job[]> {
  return db.$transaction(async (tx) => {
    // The rows stay locked until the transaction ends, and SKIP LOCKED makes
    // every other claimer pass over them: no job is claimed twice.
    const ids = (await pick(tx)).map((r) => r.id);
    if (ids.length === 0) return [];
    await tx.job.updateMany({
      where: { id: { in: ids } },
      data: {
        status: "RUNNING",
        lockedBy: workerId,
        lockedAt: now,
        heartbeatAt: now,
        startedAt: now,
        attempts: { increment: 1 },
      },
    });
    return tx.job.findMany({ where: { id: { in: ids } }, orderBy: CLAIM_ORDER });
  });
}

/** Claims up to `limit` due jobs of these types, highest priority first. */
export async function claimJobs(
  db: Db,
  opts: { workerId: string; types: string[]; limit: number; now?: Date }
): Promise<Job[]> {
  const now = opts.now ?? new Date();
  if (opts.limit < 1 || opts.types.length === 0) return [];
  return claim(db, opts.workerId, now, (tx) => tx.$queryRaw<{ id: string }[]>`
    SELECT "id" FROM "Job"
    WHERE "status" = 'QUEUED' AND "runAt" <= ${sqlTime(now)} AND "type" = ANY(${opts.types}::text[])
    ORDER BY "priority" DESC, "runAt" ASC, "createdAt" ASC
    LIMIT ${opts.limit}
    FOR UPDATE SKIP LOCKED`);
}

/** Claims one job by id if it is QUEUED and due. */
export async function claimJobById(
  db: Db,
  opts: { workerId: string; jobId: string; now?: Date }
): Promise<Job | null> {
  const now = opts.now ?? new Date();
  const [job] = await claim(db, opts.workerId, now, (tx) => tx.$queryRaw<{ id: string }[]>`
    SELECT "id" FROM "Job"
    WHERE "id" = ${opts.jobId} AND "status" = 'QUEUED' AND "runAt" <= ${sqlTime(now)}
    FOR UPDATE SKIP LOCKED`);
  return job ?? null;
}

/** Records that this process still runs these jobs. Returns the ones it still holds. */
export async function heartbeatJobs(
  db: Db,
  opts: { workerId: string; jobIds: string[]; now?: Date }
): Promise<Set<string>> {
  if (opts.jobIds.length === 0) return new Set();
  const held = { id: { in: opts.jobIds }, lockedBy: opts.workerId, status: "RUNNING" as const };
  await db.job.updateMany({ where: held, data: { heartbeatAt: opts.now ?? new Date() } });
  const rows = await db.job.findMany({ where: held, select: { id: true } });
  return new Set(rows.map((r) => r.id));
}

function heldBy(job: Pick<Job, "id">, workerId: string): Prisma.JobWhereInput {
  return { id: job.id, lockedBy: workerId, status: "RUNNING" };
}

/** The wait before attempt `attempt + 1`: 1, 5, 25 minutes, at most an hour, with ±20% jitter. */
export function backoffMs(attempt: number, random: () => number = Math.random): number {
  const base = Math.min(60_000 * 5 ** Math.max(0, attempt - 1), 3_600_000);
  return Math.round(base * (0.8 + 0.4 * random()));
}

export type JobFailure = { message: string; code?: string };

const MAX_ERROR_LENGTH = 1000;

/** Each returns false when this process no longer held the job; nothing was written then. */
export async function markSucceeded(
  db: Db,
  job: Job,
  workerId: string,
  result: Prisma.InputJsonValue | undefined,
  now: Date = new Date()
): Promise<boolean> {
  const { count } = await db.job.updateMany({
    where: heldBy(job, workerId),
    data: {
      status: "SUCCEEDED",
      finishedAt: now,
      activeKey: null,
      result: result ?? Prisma.DbNull,
      lastError: null,
      errorCode: null,
    },
  });
  return count === 1;
}

export async function markRetry(
  db: Db,
  job: Job,
  workerId: string,
  failure: JobFailure,
  now: Date = new Date(),
  delayMs: number = backoffMs(job.attempts)
): Promise<boolean> {
  const { count } = await db.job.updateMany({
    where: heldBy(job, workerId),
    data: {
      status: "QUEUED",
      runAt: new Date(now.getTime() + delayMs),
      lockedBy: null,
      lockedAt: null,
      heartbeatAt: null,
      lastError: failure.message.slice(0, MAX_ERROR_LENGTH),
      errorCode: failure.code ?? null,
    },
  });
  return count === 1;
}

export async function markFailed(
  db: Db,
  job: Job,
  workerId: string,
  failure: JobFailure,
  now: Date = new Date()
): Promise<boolean> {
  const { count } = await db.job.updateMany({
    where: heldBy(job, workerId),
    data: {
      status: "FAILED",
      finishedAt: now,
      activeKey: null,
      heartbeatAt: null,
      lastError: failure.message.slice(0, MAX_ERROR_LENGTH),
      errorCode: failure.code ?? null,
    },
  });
  return count === 1;
}

/** Back to the queue without counting the attempt: the process is shutting down. */
export async function releaseJob(
  db: Db,
  job: Job,
  workerId: string,
  now: Date = new Date()
): Promise<boolean> {
  const { count } = await db.job.updateMany({
    where: heldBy(job, workerId),
    data: {
      status: "QUEUED",
      runAt: now,
      attempts: { decrement: 1 },
      lockedBy: null,
      lockedAt: null,
      heartbeatAt: null,
    },
  });
  return count === 1;
}

/**
 * Jobs whose process stopped sending heartbeats go back to the queue, or fail
 * when they are out of attempts. Each is changed only if its row still shows
 * the heartbeat that was read, so a process that wakes up in between keeps it.
 */
export async function recoverStaleJobs(
  db: Db,
  opts: { now?: Date; staleMs?: number; siteId?: string; random?: () => number; requeueLong?: boolean } = {}
): Promise<{ requeued: number; failed: number }> {
  const now = opts.now ?? new Date();
  const cutoff = new Date(now.getTime() - (opts.staleMs ?? queueConfig().staleMs));
  const stale = await db.job.findMany({
    where: {
      status: "RUNNING",
      ...(opts.siteId && { siteId: opts.siteId }),
      OR: [{ heartbeatAt: { lt: cutoff } }, { heartbeatAt: null, lockedAt: { lt: cutoff } }],
    },
  });

  // On a serverless host nothing runs a LONG job later, so a queued one would
  // only hold the site's slot: it fails, and the person runs it again.
  const requeueLong = opts.requeueLong ?? !isServerless();
  let requeued = 0;
  let failed = 0;
  for (const job of stale) {
    const isLong = getJobHandler(job.type)?.class === "LONG";
    const retry = job.attempts < job.maxAttempts && (requeueLong || !isLong);
    const message = !retry && isLong && !requeueLong ? INTERRUPTED_RUN_AGAIN_MESSAGE : INTERRUPTED_JOB_MESSAGE;
    const { count } = await db.job.updateMany({
     
```

### Core Architecture Module: `lib/utils.ts`
```
import { clsx, type ClassValue } from "clsx"
import { extendTailwindMerge } from "tailwind-merge"

/**
 * tailwind-merge told about the named tokens in app/globals.css, so a type
 * step (text-small) is not mistaken for a colour (text-text-strong) and
 * dropped when both are on one element.
 */
const twMerge = extendTailwindMerge({
  extend: {
    theme: {
      text: ["meta", "caption", "small", "body", "section", "title", "page", "stat"],
      spacing: ["card", "stack", "section"],
      container: ["page", "narrow", "copy"],
    },
  },
})

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #57** (2026-10-06): **Crawl stuck in RUNNING after a restart makes every new crawl return 409**
  *Symptoms*: If the server process stops while a crawl runs (Ctrl+C on `npm run dev`, `docker compose pull && docker compose up -d`, a crash or an OOM kill), the Crawl row stays `RUNNING` forever. From then on every **Run crawl** for that site returns HTTP 409 "A crawl is already running", and the crawl page shows "Crawl in progress…" indefinitely. Nothing in the app ever marks the row FAILED, so the site cannot be crawled again without editing the database.  ![409 "A crawl is already running" with a stuck crawl](https://raw.githubusercontent.com/crawlseo/crawlseo/54e36fc8546d838f409fff4837816f8b69b2de2e/issues/stuck-running-409.png)  ### Steps 1. Local install, sign in once, `npm run seed:demo`. 2. Simulate a crawl orphaned by a restart:    ```sql    INSERT INTO "Crawl" (id, "siteId", status, "startedAt")    SELECT 'stuck-crawl-demo', id, 'RUNNING', now() - interval '3 hours'    FROM "Site" WHERE domain = 'quilltab.app';    ```    (Real-world variant: start a crawl on a large site and stop the dev server or restart the container mid-crawl.) 3. Open `/sites/<siteId>/crawl`: the banner reads "Crawl in progress… 0 pages found · 0 issues", and the status endpoint is polled every 3 s with no end. 4. Click **Run crawl**: `POST /api/sites/<siteId>/crawl` returns `409 {"error":"A crawl is already running","crawlId":"stuck-crawl-demo"}`. 5. Restart the server and try again: same 409.  ### Expected A crawl whose process died is detected (for example: older than a maximum duration, no heartbeat, or

- **Issue #56** (2026-10-06): **Crawl page counts disagree: 42 crawled vs 24 stored, table capped at 100**
  *Symptoms*: The Crawl / Audit header says "42 pages crawled · 24 stored", and the Crawled pages section says "24 pages stored with full metadata". Two numbers for one crawl, with no explanation of the difference.  ![Crawl page header: 42 pages crawled, 24 stored](https://raw.githubusercontent.com/crawlseo/crawlseo/54e36fc8546d838f409fff4837816f8b69b2de2e/issues/crawl-top.png)  ### Steps 1. Local install, sign in once, then `npm run seed:demo`. 2. Open the quilltab.app site, then Crawl / Audit. 3. Header: "42 pages crawled · 24 stored". Crawled pages: "24 pages stored with full metadata". The overview's Site checks card: "42 pages · 15 issues".  ### Expected Each count says what it counts, and for one completed crawl the page shows one page count. Where the page shows a subset, it says so (for example "Showing the top 100 of N pages by content score").  ### Actual and cause - **Demo data:** `scripts/seed-demo.ts` hard-codes `pagesFound: 42` but writes 24 AuditPage rows. A real crawl cannot produce that: `lib/crawler/engine.ts` sets `pagesFound = pages.length` and writes one AuditPage row for every entry of `pages` (createMany in chunks, no cap). Robots-blocked, off-host, failed and non-HTML URLs are counted by neither number. - **Real crawls are still affected, by the page's caps:** `app/(dashboard)/sites/[siteId]/crawl/page.tsx` loads at most 200 AuditPage rows (`take: 200`, ordered by content score) and calls that number "stored". It then passes `slice(0, 100)` to the table, whose foote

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

### Incident Patch 1: `23cd92a3` (2026-12-14)
**Commit Message**: GSC data you can trust: property totals, coverage, one calendar (OSS-R2) (#126)

- Cards, traffic chart and the v1/MCP overview read Google property totals per day from a new GscDailyTotal table instead of summing truncated Page rows.
- Page and keyword detail is fetched one day at a time with pagination; a day that hits the row limit is flagged as truncated.
- Every sync writes a GscImport record with range, status and counts. A day is replaced only after its rows are saved; failed days keep their old rows and the import ends partial. The Sync button reports the real outcome.
- A change is shown only when the previous period is fully covered; otherwise "No previous period yet" or "New traffic".
- One Pacific calendar for the dashboard, chart, rank history and v1, ending on the last complete Google day. v1 adds a coverage field; Bing keeps its own calendar.
- Search Console requests get a 60 second timeout combined with the job stop signal.
- Additive migration. The first sync after deploy backfills 184 days of totals and 56 days of detail; until then cards show the old sums with a Partial data note.

**File**: `CHANGELOG.md` (modified, +24/-0)
```diff
@@ -46,6 +46,30 @@ Notable changes per release. Releases before 0.3.3 are described on the
   Read through `GET /api/v1/sites/{siteId}/index-status` and the MCP tool
   `get_index_status`. `SCHEDULE_INDEX_STATUS_HOURS=0` turns it off.
 
+### Fixed
+
+- **Search Console numbers you can trust.** The clicks, impressions,
+  position and CTR cards, the traffic chart and the `/api/v1` and MCP
+  overview now read Google's property totals per day (dimensions `date`
+  only) from a new `GscDailyTotal` table, instead of adding up Page rows
+  that one 25,000-row request had cut short on larger sites. Page and
+  keyword detail is fetched one day at a time with pagination; a day that
+  reaches Google's 50,000 rows a day is marked truncated. Every sync leaves a
+  `GscImport` record (range, status, counts). A row that cannot be saved no
+  longer ends in "success": the sync says how many days it imported, how
+  many were truncated, or which days it could not save and why, and a day
+  is only replaced once its new rows are all in. A change is shown only when
+  the period before is fully covered; otherwise the card says "No previous
+  period yet" (or "New traffic" when that period was a verified zero), so a
+  first sync no longer shows +100%. "Today" is resolved in Pacific time,
+  Google's calendar for Search Console days, and the dashboard, chart, rank
+  history and `/api/v1` all use the same ranges, ending on the last complete
+  Google day; `/api/v1` keywords, pages and traffic add a `coverage` object.
+  Search Console requests time out after 60 seconds and stop with the job.
+  Migration `20261214000000_gsc_totals_coverage` is additive. The first sync
+  after the upgrade backfills 184 days of totals and 56 days of detail;
+  until then the cards show the old sums with a "Partial data" note.
+
 ## 0.4.0 (2026-12-08)
 
 v0.4.0: new design system, IconMCP icons, consistent page header, llms.txt
```

**File**: `README.md` (modified, +10/-0)
```diff
@@ -372,6 +372,16 @@ stays off whatever a user set. Scheduled crawls and vitals checks need the
 worker or an app in inline mode, so on Vercel these settings apply only when a
 worker is connected to the same database.
 
+### Search Console data
+
+What a GSC sync stores, and how the dashboard counts it:
+
+- **Totals:** Google's property totals per day (`searchanalytics.query` with dimensions `date` only), for the last 184 days, in one request. The clicks, impressions, position and CTR cards, the traffic chart and the `/api/v1` and MCP overview read these, so no row limit and no anonymised query makes them undercount. Only days Google calls final are stored. A final day with no row from Google is stored as zero.
+- **Detail:** pages and keywords one day at a time, paging through Google's 25,000 rows per request. Google returns at most 50,000 rows per day: a day that reaches that is marked truncated, and its totals stay whole. A regular sync refreshes 28 days; the first sync of a property fetches 56, so a 28-day period has a full period before it.
+- **Honest outcome:** each sync leaves an import record with its range, status (complete, partial, failed) and counts. A day is replaced only after all of its rows are saved; a day whose request or write fails keeps its earlier rows, and the Sync button says how many days were imported, truncated or not saved, and why.
+- **Comparisons:** a change is shown only when the period before is fully covered. Otherwise a card says "No previous period yet", or "New traffic" when Google reported zero for that period.
+- **Calendar:** Search Console days are Pacific time. "Today" is resolved in `America/Los_Angeles`, and the default ranges of the dashboard, the chart, rank history and `/api/v1` end on the last complete Google day (today minus 3 days). Explicit `startDate` and `endDate` in `/api/v1` are kept as given; keywords, pages and traffic also return `coverage` for the period. Bing keeps its own calendar.
+
 ### Google AI data
 
 Since 9 December 2026 the Search Console API reports Google's generative AI performance: `searchanalytics.query` with `"scope": "generativeAi"`. After every GSC sync (scheduled, from the Sync button, or when a site is added) the app queues a `gsc-ai-sync` job that asks for it:
```

**File**: `app/api/gsc/sync/route.test.ts` (modified, +68/-91)
```diff
@@ -1,6 +1,6 @@
-import { afterAll, beforeEach, describe, expect, it, vi } from "vitest";
+import { beforeEach, describe, expect, it, vi } from "vitest";
 
-const { db, fetchSearchAnalytics, fetchPageAnalytics, FakeReauthError } = vi.hoisted(() => {
+const { db, runGSCSync, FakeReauthError } = vi.hoisted(() => {
   class FakeReauthError extends Error {
     constructor() {
       super("Google access expired");
@@ -10,26 +10,16 @@ const { db, fetchSearchAnalytics, fetchPageAnalytics, FakeReauthError } = vi.hoi
   return {
     db: {
       site: { findUnique: vi.fn() },
-      keyword: { upsert: vi.fn() },
-      page: { upsert: vi.fn() },
     },
-    fetchSearchAnalytics: vi.fn(),
-    fetchPageAnalytics: vi.fn(),
+    runGSCSync: vi.fn(),
     FakeReauthError,
   };
 });
 
 vi.mock("@/lib/db", () => ({ db }));
 vi.mock("@/lib/auth", () => ({ auth: vi.fn(async () => ({ user: { id: "user-1" } })) }));
-vi.mock("@/lib/google", async () => {
-  const { gscDate } = await import("@/lib/google/gsc-date");
-  return {
-    fetchSearchAnalytics,
-    fetchPageAnalytics,
-    gscDate,
-    ReauthRequiredError: FakeReauthError,
-  };
-});
+vi.mock("@/lib/google", () => ({ ReauthRequiredError: FakeReauthError }));
+vi.mock("@/lib/workers/gsc-sync", () => ({ runGSCSync }));
 
 const { requestSiteJob, dispatchJob } = vi.hoisted(() => ({
   requestSiteJob: vi.fn(async () => ({ job: { id: "job-1", status: "QUEUED" }, created: true })),
@@ -40,40 +30,46 @@ vi.mock("@/lib/jobs/dispatch", () => ({ dispatchJob }));
 
 import type { Job, PrismaClient } from "@prisma/client";
 import { POST } from "./route";
-import { syncGSCDataForSite } from "@/lib/workers/gsc-sync";
 import { getJobHandler, GSC_SYNC_JOB } from "@/lib/jobs/handlers";
 import { JobError } from "@/lib/jobs/types";
 
+// The sync itself (dates, pagination, writes) is tested on a real database in
+// lib/workers/gsc-sync.test.ts. Here: the route that queues it and the job
+// that runs it.
+
+const signal = new AbortController().signal;
+
 /** The sync the route queues, run the way the queue runs it. */
-function runSyncJob() {
+function runSyncJob(deadline?: number) {
   const job = { id: "job-1", siteId: "site-1", type: GSC_SYNC_JOB, attempts: 1, maxAttempts: 3 } as Job;
   return getJobHandler(GSC_SYNC_JOB)!.run({
     db: db as unknown as PrismaClient,
     job,
     workerId: "test",
-    signal: new AbortController().signal,
+    signal,
+    deadline,
   });
 }
 
-const GSC_DAY = "2026-09-14";
-const keywordRow = {
-  query: "crm for startups",
-  page: "https://quilltab.app/pricing",
-  date: GSC_DAY,
-  device: "MOBILE",
-  country: "usa",
-  clicks: 7,
-  impressions: 120,
-  ctr: 0.058,
-  position: 4.2,
-};
-const pageRow = {
-  page: "https://quilltab.app/pricing",
-  date: GSC_DAY,
-  clicks: 9,
-  impressions: 150,
-  ctr: 0.06,
-  position: 3.9,
+const syncResult = {
+  success: true,
+  status: "partial",
+  importId: "imp-1",
+  backfill: false,
+  keywordsInserted: 40,
+  pagesInserted: 90,
+  startDate: "2026-11-14",
+  endDate: "2026-12-11",
+  totalsStartDate: "2026-06-13",
+  totalsEndDate: "2026-12-11",
+  daysWithTotals: 182,
+  daysEmpty: 3,
+  daysTotal: 28,
+  daysImported: 27,
+  daysTruncated: 2,
+  daysFailed: 1,
+  rowsRejected: 5,
+  failureReason: "Search Console request failed: 500 Internal Server Error",
 };
 
 function syncRequest() {
@@ -83,54 +79,16 @@ function syncRequest() {
   });
 }
 
-function writtenDates() {
-  return {
-    keyword: db.keyword.upsert.mock.calls.map(([args]) => [
-      args.where.siteId_query_date.date.toISOString(),
-      args.create.date.toISOString(),
-    ]),
-    page: db.page.upsert.mock.calls.map(([args]) => [
-      args.where.siteId_url_date.date.toISOString(),
-      args.create.date.toISOString(),
-    ]),
-  };
-}
-
-const originalTZ = process.env.TZ;
-
 beforeEach(() => {
   vi.clearAllMocks();
-  vi.spyOn(console, "log").mockImplementation(() => {});
-  db.site.findUnique.mockResolvedValue({ userId: "user-1", gscProperty: "sc-domain:quilltab.app" });
-  fetchSearchAnalytics.mockResolvedValue([keywordRow]);
-  fetchPageAnalytics.mockResolvedValue([pageRow]);
-});
-
-afterAll(() => {
-  process.env.TZ = originalTZ;
-});
-
-describe.each(["Europe/Madrid", "America/New_York"])("GSC sync under TZ=%s", (tz) => {
-  it("the sync job and the worker write the same date for the same GSC row", async () => {
-    process.env.TZ = tz;
-
-    await runSyncJob();
-    const fromRoute = writtenDates();
-
-    vi.clearAllMocks();
-    db.site.findUnique.mockResolvedValue({ userId: "user-1", gscProperty: "sc-domain:quilltab.app" });
-    fetchSearchAnalytics.mockResolvedValue([keywordRow]);
-    fetchPageAnalytics.mockResolvedValue([pageRow]);
-
-    const result = await syncGSCDataForSite("user-1", "site-1");
-    expect(result.success).toBe(true);
-    const fromWorker = writtenDates();
-
-    const utcMidnight = "2026-09-14T00:00:00.000Z";
-    expect(fromRoute.keyword).toEqual([[utcMidnight, utcMi
```

**File**: `app/api/sites/[siteId]/rank-history/route.ts` (modified, +9/-6)
```diff
@@ -1,5 +1,6 @@
 import { auth } from "@/lib/auth";
 import { db } from "@/lib/db";
+import { dayLabel, gscDate, gscRange } from "@/lib/google/gsc-date";
 
 export async function GET(
   req: Request,
@@ -22,7 +23,8 @@ export async function GET(
 
     const url = new URL(req.url);
     const query = url.searchParams.get("query");
-    const days = parseInt(url.searchParams.get("days") || "90", 10);
+    const requested = parseInt(url.searchParams.get("days") || "90", 10);
+    const days = Number.isFinite(requested) ? Math.min(Math.max(requested, 1), 490) : 90;
 
     if (!query) {
       return Response.json(
@@ -31,9 +33,10 @@ export async function GET(
       );
     }
 
-    const startDate = new Date();
-    startDate.setDate(startDate.getDate() - days);
-    startDate.setHours(0, 0, 0, 0);
+    // The shared GSC calendar (Pacific days, stored as UTC midnight), as on
+    // the dashboard. No upper bound: a rank snapshot can be newer than the
+    // last complete Google day.
+    const startDate = gscDate(gscRange(days).start);
 
     // Fetch from both Keyword table and RankSnapshot in parallel
     const [keywordRows, snapshots] = await Promise.all([
@@ -75,7 +78,7 @@ export async function GET(
 
     // Aggregate keyword rows by date (may have multiple per date for different devices/countries)
     for (const row of keywordRows) {
-      const dateStr = row.date.toISOString().split("T")[0];
+      const dateStr = dayLabel(row.date);
       const existing = byDate.get(dateStr);
       if (existing) {
         existing.clicks += row.clicks;
@@ -97,7 +100,7 @@ export async function GET(
 
     // Overlay RankSnapshot data (takes precedence)
     for (const snap of snapshots) {
-      const dateStr = snap.date.toISOString().split("T")[0];
+      const dateStr = dayLabel(snap.date);
       byDate.set(dateStr, {
         date: dateStr,
         position: snap.position,
```

**File**: `components/dashboard/metrics.test.tsx` (added, +85/-0)
```diff
@@ -0,0 +1,85 @@
+import { renderToStaticMarkup } from "react-dom/server";
+import { beforeEach, describe, expect, it, vi } from "vitest";
+
+const { getSitePeriodMetrics } = vi.hoisted(() => ({ getSitePeriodMetrics: vi.fn() }));
+vi.mock("@/lib/seo-metrics", async (importOriginal) => ({
+  ...(await importOriginal<typeof import("@/lib/seo-metrics")>()),
+  getSitePeriodMetrics,
+}));
+vi.mock("@/lib/db", () => ({ db: {} }));
+
+import { DashboardMetrics } from "./metrics";
+import type { SitePeriodMetrics } from "@/lib/seo-metrics";
+
+const coverage = (complete: boolean, missingDays = 0) => ({
+  startDate: "2026-11-14",
+  endDate: "2026-12-11",
+  days: 28,
+  coveredDays: 28 - missingDays,
+  emptyDays: 0,
+  missingDays,
+  truncatedDays: 0,
+  complete,
+});
+
+const metrics = (over: Partial<SitePeriodMetrics>): SitePeriodMetrics => ({
+  current: { clicks: 1200, impressions: 40_000, avgPosition: 8.2, avgCtr: 0.03, uniqueKeywords: 10 },
+  previous: { clicks: 0, impressions: 0, avgPosition: 0, avgCtr: 0, uniqueKeywords: 0 },
+  deltas: { clicks: 0, impressions: 0, avgPosition: 0, avgCtr: 0 },
+  source: "totals",
+  partial: false,
+  coverage: { current: coverage(true), previous: coverage(false, 28) },
+  comparison: "no-previous",
+  ...over,
+});
+
+const render = async () => renderToStaticMarkup(await DashboardMetrics({ siteId: "s1", days: 28 }));
+
+beforeEach(() => getSitePeriodMetrics.mockReset());
+
+describe("Overview cards", () => {
+  it("first sync: no previous period, no +100% and no change in places", async () => {
+    getSitePeriodMetrics.mockResolvedValue(metrics({}));
+    const html = await render();
+    expect(html.match(/No previous period yet/g)).toHaveLength(4);
+    expect(html).not.toContain("100");
+    expect(html).not.toContain("places");
+    expect(html).not.toContain("No change");
+  });
+
+  it("New traffic when the period before is a verified zero", async () => {
+    getSitePeriodMetrics.mockResolvedValue(metrics({ comparison: "new-traffic", coverage: { current: coverage(true), previous: coverage(true) } }));
+    const html = await render();
+    expect(html.match(/New traffic/g)).toHaveLength(2);
+    expect(html.match(/No previous period yet/g)).toHaveLength(2);
+  });
+
+  it("shows the change when both periods are covered", async () => {
+    getSitePeriodMetrics.mockResolvedValue(
+      metrics({
+        comparison: "delta",
+        previous: { clicks: 1000, impressions: 40_000, avgPosition: 9.2, avgCtr: 0.025, uniqueKeywords: 9 },
+        deltas: { clicks: 20, impressions: 0, avgPosition: 1, avgCtr: 20 },
+        coverage: { current: coverage(true), previous: coverage(true) },
+      })
+    );
+    const html = await render();
+    expect(html).toContain("+20.0%");
+    expect(html).toContain("+1.0 places");
+    expect(html).toContain("+0.5 pt");
+  });
+
+  it("marks totals summed from old Page rows as partial data", async () => {
+    getSitePeriodMetrics.mockResolvedValue(metrics({ source: "pages", partial: true, comparison: "delta" }));
+    expect(await render()).toContain("Partial data: these totals add up stored pages and can undercount.");
+  });
+
+  it("says how many days of the period are not in yet", async () => {
+    getSitePeriodMetrics.mockResolvedValue(
+      metrics({ comparison: "current-incomplete", coverage: { current: coverage(false, 2), previous: coverage(true) } })
+    );
+    const html = await render();
+    expect(html).toContain("Latest days not in yet");
+    expect(html).toContain("2 of 28 days from 14 Nov to 11 Dec are not in yet.");
+  });
+});
```

**File**: `components/dashboard/metrics.tsx` (modified, +76/-33)
```diff
@@ -1,5 +1,5 @@
-import { getSitePeriodMetrics, formatCompact, formatCtr } from "@/lib/seo-metrics";
-import { signed } from "@/lib/format";
+import { getSitePeriodMetrics, formatCompact, formatCtr, type Comparison } from "@/lib/seo-metrics";
+import { formatDay, signed } from "@/lib/format";
 import { cn } from "@/lib/utils";
 import { Stat } from "@/components/ui/stat";
 
@@ -8,24 +8,45 @@ interface MetricsProps {
   days?: number;
 }
 
+/**
+ * The line under a card's value when there is no real change to show.
+ * "New traffic" only fits the counts: a position or CTR has nothing before it.
+ */
+export function comparisonNote(comparison: Comparison, kind: "count" | "ratio"): string | null {
+  switch (comparison) {
+    case "delta":
+      return null;
+    case "new-traffic":
+      return kind === "count" ? "New traffic" : "No previous period yet";
+    case "current-incomplete":
+      return "Latest days not in yet";
+    case "no-previous":
+      return "No previous period yet";
+  }
+}
+
 /**
  * KPI tile from the Overview board: the shared Stat, with the change under
  * the value. The page meta line already says which two periods are compared,
- * so the delta carries no words beyond its unit.
+ * so the delta carries no words beyond its unit. Without a comparable period
+ * before it, the tile says so instead of showing a change.
  */
 function MetricCard({
   label,
   value,
   delta,
   deltaLabel,
+  note,
 }: {
   label: string;
   value: string;
   /** Positive is better. */
   delta: number;
   deltaLabel: string;
+  note: string | null;
 }) {
   const isFlat = !Number.isFinite(delta) || Math.abs(delta) < 0.05;
+  const isNew = note === "New traffic";
 
   return (
     <Stat
@@ -34,48 +55,70 @@ function MetricCard({
       sub={
         <span
           className={cn(
-            "block truncate font-data whitespace-nowrap",
-            isFlat ? "text-muted-foreground" : delta > 0 ? "text-success" : "text-danger"
+            "block truncate whitespace-nowrap",
+            note ? (isNew ? "text-success" : "text-muted-foreground") : "font-data",
+            !note && (isFlat ? "text-muted-foreground" : delta > 0 ? "text-success" : "text-danger")
           )}
         >
-          {isFlat ? "No change" : deltaLabel}
+          {note ?? (isFlat ? "No change" : deltaLabel)}
         </span>
       }
     />
   );
 }
 
 export async function DashboardMetrics({ siteId, days = 28 }: MetricsProps) {
-  const { current, previous, deltas } = await getSitePeriodMetrics(siteId, days);
+  const { current, previous, deltas, comparison, partial, coverage } = await getSitePeriodMetrics(siteId, days);
   // CTR moves in percentage points, not as a percent of itself.
-  const ctrPoints = (current.avgCtr - previous.avgCtr) * 100;
+  const ctrPoints = comparison === "delta" ? (current.avgCtr - previous.avgCtr) * 100 : 0;
+  const countNote = comparisonNote(comparison, "count");
+  const ratioNote = comparisonNote(comparison, "ratio");
 
   return (
-    <div className="grid grid-cols-1 gap-3 sm:grid-cols-2 xl:grid-cols-4">
-      <MetricCard
-        label="Clicks"
-        value={formatCompact(current.clicks)}
-        delta={deltas.clicks}
-        deltaLabel={`${signed(deltas.clicks)}%`}
-      />
-      <MetricCard
-        label="Impressions"
-        value={formatCompact(current.impressions)}
-        delta={deltas.impressions}
-        deltaLabel={`${signed(deltas.impressions)}%`}
-      />
-      <MetricCard
-        label="Average position"
-        value={current.avgPosition > 0 ? current.avgPosition.toFixed(1) : "n/a"}
-        delta={deltas.avgPosition}
-        deltaLabel={`${signed(deltas.avgPosition)} places`}
-      />
-      <MetricCard
-        label="CTR"
-        value={formatCtr(current.avgCtr)}
-        delta={ctrPoints}
-        deltaLabel={`${signed(ctrPoints)} pt`}
-      />
+    <div className="flex flex-col gap-2">
+      <div className="grid grid-cols-1 gap-3 sm:grid-cols-2 xl:grid-cols-4">
+        <MetricCard
+          label="Clicks"
+          value={formatCompact(current.clicks)}
+          delta={deltas.clicks}
+          deltaLabel={`${signed(deltas.clicks)}%`}
+          note={countNote}
+        />
+        <MetricCard
+          label="Impressions"
+          value={formatCompact(current.impressions)}
+          delta={deltas.impressions}
+          deltaLabel={`${signed(deltas.impressions)}%`}
+          note={countNote}
+        />
+        <MetricCard
+          label="Average position"
+          value={current.avgPosition > 0 ? current.avgPosition.toFixed(1) : "n/a"}
+          delta={deltas.avgPosition}
+          deltaLabel={`${signed(deltas.avgPosition)} places`}
+          note={ratioNote}
+        />
+        <MetricCard
+          label="CTR"
+          value={formatCtr(current.avgCtr)}
+          delta={ctrPoints}
+          deltaLabel={`${signed(ctrPoints)} pt`}
+          note={ratioNote}
+        />
+      </div>
+      {partial ? (
+        <p cl
```

**File**: `components/dashboard/traffic-chart.test.ts` (added, +28/-0)
```diff
@@ -0,0 +1,28 @@
+import { describe, expect, it } from "vitest";
+import { fillDays } from "./traffic-chart";
+import { gscRange } from "@/lib/google/gsc-date";
+
+describe("traffic chart days", () => {
+  // 18:00 on 13 Dec in Los Angeles, already 14 Dec in UTC.
+  const now = new Date("2026-12-14T02:00:00Z");
+
+  it("spans the period on the shared GSC calendar: verified zeros stay 0, missing days stay null", () => {
+    const series = fillDays(
+      [
+        { date: "2026-12-04", clicks: 0, impressions: 0 },
+        { date: "2026-12-10", clicks: 9, impressions: 90 },
+      ],
+      7,
+      now
+    );
+    expect(series.map((d) => d.date)).toEqual(["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08", "2026-12-09", "2026-12-10"]);
+    expect({ start: series[0].date, end: series.at(-1)!.date }).toEqual(gscRange(7, now));
+    expect(series[0]).toEqual({ date: "2026-12-04", clicks: 0, impressions: 0 });
+    expect(series[1].clicks).toBeNull();
+    expect(series[6].clicks).toBe(9);
+  });
+
+  it("draws nothing before any data", () => {
+    expect(fillDays([], 28, now)).toEqual([]);
+  });
+});
```

**File**: `components/dashboard/traffic-chart.tsx` (modified, +13/-14)
```diff
@@ -2,6 +2,7 @@
 
 import { useEffect, useMemo, useState } from "react";
 import { formatDay } from "@/lib/format";
+import { eachDay, gscRange } from "@/lib/google/gsc-date";
 
 interface TrafficChartProps {
   siteId: string;
@@ -17,22 +18,20 @@ interface ChartData {
 type Day = { date: string; clicks: number | null; impressions: number | null };
 
 
-/** Every calendar day from the first synced day to today; days GSC has not reported stay null. */
-function fillDays(data: ChartData[]): Day[] {
+/**
+ * Every day of the period, from the shared GSC calendar (gscRange: Pacific
+ * days, ending on the last complete Google day), so the chart shows the same
+ * days as the cards. A day Search Console has not reported stays null; a day
+ * Google verified as empty comes back as 0.
+ */
+export function fillDays(data: ChartData[], days: number, now: Date = new Date()): Day[] {
   if (data.length === 0) return [];
   const byDate = new Map(data.map((d) => [d.date, d]));
-  const out: Day[] = [];
-  const end = new Date().toISOString().slice(0, 10);
-  for (
-    let t = Date.parse(`${data[0].date}T00:00:00Z`);
-    new Date(t).toISOString().slice(0, 10) <= end;
-    t += 86_400_000
-  ) {
-    const date = new Date(t).toISOString().slice(0, 10);
+  const { start, end } = gscRange(days, now);
+  return eachDay(start, end).map((date) => {
     const row = byDate.get(date);
-    out.push({ date, clicks: row?.clicks ?? null, impressions: row?.impressions ?? null });
-  }
-  return out;
+    return { date, clicks: row?.clicks ?? null, impressions: row?.impressions ?? null };
+  });
 }
 
 /**
@@ -71,7 +70,7 @@ export function TrafficChart({ siteId, days = 90 }: TrafficChartProps) {
     };
   }, [siteId, days]);
 
-  const series = useMemo(() => fillDays(data), [data]);
+  const series = useMemo(() => fillDays(data, days), [data, days]);
   const max = Math.max(1, ...series.map((d) => d.clicks ?? 0));
   const missing = series.filter((d) => d.clicks === null).length;
 
```

---

### Incident Patch 2: `5c3b7a74` (2026-12-14)
**Commit Message**: Honest numbers: alerts, scoping, backlinks, health (OSS-R1) (#125)

- Traffic drop alert fires on a fall to zero: the noise floor applies to the previous period.
- Traffic and position alerts do not fire without a previous period.
- Default alert rules are created idempotently, no longer during page render; Evaluate now runs the per-site job through the queue and reports what fired.
- The All sites page and dashboard layout require a user id before any query.
- Backlinks stay provider-only; crawl data is shown as outbound links, with distinct states for not connected, failed and empty.
- /api/health returns a minimal response without database error text.
- Saved keyword and site delete actions get labels, focus return and announced outcomes.
- .dockerignore excludes every .env* file and local credential files.

**File**: `.dockerignore` (modified, +30/-2)
```diff
@@ -6,8 +6,6 @@ PLAN.md
 node_modules
 npm-debug.log
 .next
-.env.local
-.env
 .DS_Store
 .vscode
 .idea
@@ -16,3 +14,33 @@ dist
 build
 *.log
 packages/mcp/dist
+
+# Secrets never go into the build context: every .env file (.env,
+# .env.local, .env.production, .env.*.local and the rest) at any depth,
+# except the example. Patterns without **/ match only at the root.
+**/.env*
+!.env.example
+!**/.env.example
+
+# Local credentials and tool state.
+**/.vercel
+**/.claude
+**/.aws
+**/.azure
+**/.gcloud
+**/.config
+**/.ssh
+**/.gnupg
+**/.docker
+**/.kube
+**/.netrc
+**/.npmrc
+**/.pypirc
+**/.secrets
+**/secrets
+**/*.pem
+**/*.key
+**/*.p12
+**/*.pfx
+**/service-account*.json
+**/credentials*.json
```

**File**: `app/(dashboard)/layout.test.tsx` (added, +48/-0)
```diff
@@ -0,0 +1,48 @@
+import { beforeEach, describe, expect, it, vi } from "vitest";
+
+// The dashboard layout lists the user's sites in the sidebar. Prisma drops a
+// filter whose value is undefined, so a session without a user id must never
+// reach the query: it would list every site on the server.
+
+const { auth, db } = vi.hoisted(() => ({
+  auth: vi.fn(async (): Promise<unknown> => ({ user: { id: "user-1", email: "a@b.example" } })),
+  db: {
+    site: { findMany: vi.fn(async () => [{ id: "site-a", domain: "a.example" }]) },
+    page: { groupBy: vi.fn(async () => []) },
+  },
+}));
+
+vi.mock("@/lib/auth", () => ({ auth }));
+vi.mock("@/lib/db", () => ({ db }));
+vi.mock("next/navigation", () => ({
+  redirect: vi.fn((to: string) => {
+    throw new Error(`redirect:${to}`);
+  }),
+}));
+vi.mock("@/components/layout/app-shell", () => ({ AppShell: () => null }));
+vi.mock("@/lib/update-check", () => ({ availableUpdate: () => null }));
+vi.mock("@/lib/cloud-hints", () => ({ cloudHintsEnabled: () => false }));
+
+const { default: DashboardLayout } = await import("./layout");
+
+beforeEach(() => {
+  db.site.findMany.mockClear();
+  db.page.groupBy.mockClear();
+});
+
+describe("dashboard layout", () => {
+  it("queries the signed-in user's sites", async () => {
+    await DashboardLayout({ children: null });
+    expect(db.site.findMany).toHaveBeenCalledWith(expect.objectContaining({ where: { userId: "user-1" } }));
+  });
+
+  it.each([null, {}, { user: null }, { user: {} }, { user: { id: "" } }, { user: { email: "a@b.example" } }])(
+    "sends session %j to login and runs no query",
+    async (session) => {
+      auth.mockResolvedValueOnce(session);
+      await expect(DashboardLayout({ children: null })).rejects.toThrow("redirect:/login");
+      expect(db.site.findMany).not.toHaveBeenCalled();
+      expect(db.page.groupBy).not.toHaveBeenCalled();
+    }
+  );
+});
```

**File**: `app/(dashboard)/layout.tsx` (modified, +5/-3)
```diff
@@ -12,13 +12,15 @@ export default async function DashboardLayout({
   children: React.ReactNode;
 }) {
   const session = await auth();
-
-  if (!session) {
+  // A session without a user id is no session: Prisma drops a filter whose
+  // value is undefined, so the query below would list every site on the server.
+  const userId = session?.user?.id;
+  if (!session || !userId) {
     redirect("/login");
   }
 
   const sites = await db.site.findMany({
-    where: { userId: session.user?.id },
+    where: { userId },
     select: { id: true, domain: true },
     orderBy: { domain: "asc" },
   });
```

**File**: `app/(dashboard)/sites/[siteId]/alerts/page.test.tsx` (modified, +34/-3)
```diff
@@ -20,10 +20,20 @@ const { db } = vi.hoisted(() => ({
   },
 }));
 
-vi.mock("@/lib/auth", () => ({ auth: vi.fn(async () => ({ user: { id: "user-1" } })) }));
+const { auth, ensureDefaultAlerts } = vi.hoisted(() => ({
+  auth: vi.fn(async (): Promise<unknown> => ({ user: { id: "user-1" } })),
+  ensureDefaultAlerts: vi.fn(async () => undefined),
+}));
+vi.mock("@/lib/auth", () => ({ auth }));
 vi.mock("@/lib/db", () => ({ db }));
-vi.mock("@/lib/alerts/evaluate", () => ({ ensureDefaultAlerts: vi.fn(async () => undefined) }));
-vi.mock("next/navigation", () => ({ redirect: vi.fn(), useRouter: () => ({ refresh: () => {} }) }));
+vi.mock("@/lib/alerts/evaluate", () => ({ ensureDefaultAlerts }));
+// Like Next's redirect, this one ends the render.
+vi.mock("next/navigation", () => ({
+  redirect: vi.fn((to: string) => {
+    throw new Error(`redirect:${to}`);
+  }),
+  useRouter: () => ({ refresh: () => {} }),
+}));
 
 const { default: AlertsPage } = await import("./page");
 
@@ -36,4 +46,25 @@ describe("alerts page", () => {
     expect(html).toContain('href="/settings#webhook"');
     expect(html).toContain('href="/settings#email"');
   });
+
+  it("only reads: rendering adds no alert rows", async () => {
+    ensureDefaultAlerts.mockClear();
+    await AlertsPage({ params: Promise.resolve({ siteId: "site-1" }) });
+    expect(ensureDefaultAlerts).not.toHaveBeenCalled();
+  });
+
+  it("says how to add rules when the site has none", async () => {
+    db.alert.findMany.mockResolvedValueOnce([]);
+    const html = renderToStaticMarkup(await AlertsPage({ params: Promise.resolve({ siteId: "site-1" }) }));
+    expect(html).toContain("This site has no alert rules. Click Evaluate now to add the default rules and check them.");
+  });
+
+  it.each([null, {}, { user: {} }, { user: { id: "" } }])("sends session %j to login before any query", async (session) => {
+    db.site.findUnique.mockClear();
+    db.alert.findMany.mockClear();
+    auth.mockResolvedValueOnce(session);
+    await expect(AlertsPage({ params: Promise.resolve({ siteId: "site-1" }) })).rejects.toThrow("redirect:/login");
+    expect(db.site.findUnique).not.toHaveBeenCalled();
+    expect(db.alert.findMany).not.toHaveBeenCalled();
+  });
 });
```

**File**: `app/(dashboard)/sites/[siteId]/alerts/page.tsx` (modified, +35/-28)
```diff
@@ -2,7 +2,6 @@ import { auth } from "@/lib/auth";
 import { db } from "@/lib/db";
 import Link from "next/link";
 import { redirect } from "next/navigation";
-import { ensureDefaultAlerts } from "@/lib/alerts/evaluate";
 import { PageHeader } from "@/components/ui/page-header";
 import { dataAsOf } from "@/lib/data-as-of";
 import { EvaluateAlertsButton } from "@/components/sites/evaluate-alerts-button";
@@ -28,18 +27,20 @@ interface Props {
 
 export default async function AlertsPage({ params }: Props) {
   const session = await auth();
+  const userId = session?.user?.id;
+  if (!userId) redirect("/login");
   const { siteId } = await params;
 
   const site = await db.site.findUnique({
     where: { id: siteId },
     select: { userId: true, domain: true },
   });
-  if (!site || site.userId !== session?.user?.id) redirect("/sites");
-
-  await ensureDefaultAlerts(session!.user!.id, siteId);
+  if (!site || site.userId !== userId) redirect("/sites");
 
+  // Rendering only reads: the default alerts are added when the site is added
+  // and before each evaluation (lib/alerts/evaluate.ts), never here.
   const alerts = await db.alert.findMany({
-    where: { userId: session!.user!.id, siteId },
+    where: { userId, siteId },
     orderBy: { type: "asc" },
   });
 
@@ -49,7 +50,7 @@ export default async function AlertsPage({ params }: Props) {
         title="Alerts"
         description="Rules for traffic drops, position changes, crawl health, mostly noindex sites and vitals."
         slot={{ kind: "as-of", date: await dataAsOf.gsc(siteId) }}
-        actions={<EvaluateAlertsButton />}
+        actions={<EvaluateAlertsButton siteId={siteId} />}
       >
         <p className="text-small text-muted-foreground">
           Checked after each GSC or Bing sync, after each crawl and when you click Evaluate now. Fired alerts show here
@@ -65,29 +66,35 @@ export default async function AlertsPage({ params }: Props) {
         </p>
       </PageHeader>
 
-      <div className="panel divide-y divide-border-soft">
-        {alerts.map((a) => (
-          <div
-            key={a.id}
-            className="flex flex-col gap-2 px-5 py-4 sm:flex-row sm:items-center sm:justify-between"
-          >
-            <div>
-              <p className="text-small font-medium text-text-strong">
-                {alertLabel(a.type)}
-              </p>
-              <p className="text-xs text-muted-foreground">
-                {a.lastFired
-                  ? `Last fired ${formatDay(a.lastFired, { year: true, time: true })}`
-                  : "Never fired"}
-              </p>
-              <p className="mt-1 font-data text-[11px] text-muted-foreground">
-                {JSON.stringify(a.config)}
-              </p>
+      {alerts.length === 0 ? (
+        <p className="panel px-5 py-4 text-small text-muted-foreground">
+          This site has no alert rules. Click Evaluate now to add the default rules and check them.
+        </p>
+      ) : (
+        <div className="panel divide-y divide-border-soft">
+          {alerts.map((a) => (
+            <div
+              key={a.id}
+              className="flex flex-col gap-2 px-5 py-4 sm:flex-row sm:items-center sm:justify-between"
+            >
+              <div>
+                <p className="text-small font-medium text-text-strong">
+                  {alertLabel(a.type)}
+                </p>
+                <p className="text-xs text-muted-foreground">
+                  {a.lastFired
+                    ? `Last fired ${formatDay(a.lastFired, { year: true, time: true })}`
+                    : "Never fired"}
+                </p>
+                <p className="mt-1 font-data text-[11px] text-muted-foreground">
+                  {JSON.stringify(a.config)}
+                </p>
+              </div>
+              <Pill tone={a.enabled ? "success" : "muted"}>{a.enabled ? "Enabled" : "Off"}</Pill>
             </div>
-            <Pill tone={a.enabled ? "success" : "muted"}>{a.enabled ? "Enabled" : "Off"}</Pill>
-          </div>
-        ))}
-      </div>
+          ))}
+        </div>
+      )}
     </div>
   );
 }
```

**File**: `app/(dashboard)/sites/page.test.ts` (modified, +32/-6)
```diff
@@ -8,18 +8,21 @@ vi.mock("@/lib/period-server", () => ({ getPeriod: async () => 28 }));
 // a sync can legitimately store pages and zero keywords. The All sites home
 // (once the portfolio dashboard) used to treat "no keywords" as "no sync yet": the onboarding
 // checklist kept demanding a first sync and the site card hid its metrics
-// behind "Waiting for first GSC sync…" — even though the Page model (the
+// behind "Waiting for first GSC sync…", even though the Page model (the
 // source for those metrics, see lib/seo-metrics.ts) already has data.
 
 const counts = vi.hoisted(() => ({ keywords: 0, pages: 0, crawls: 0 }));
 const siteRows = vi.hoisted(() => ({ empty: false }));
 
-vi.mock("@/lib/auth", () => ({ auth: async () => ({ user: { id: "user-1" } }) }));
+const auth = vi.hoisted(() => vi.fn(async (): Promise<unknown> => ({ user: { id: "user-1" } })));
+const findMany = vi.hoisted(() => vi.fn());
+vi.mock("@/lib/auth", () => ({ auth }));
 vi.mock("@/lib/db", () => ({
   db: {
     site: {
-      findMany: async () =>
-        siteRows.empty
+      findMany: async (...args: unknown[]) => {
+        findMany(...args);
+        return siteRows.empty
           ? []
           : [
               {
@@ -29,7 +32,8 @@ vi.mock("@/lib/db", () => ({
                 createdAt: new Date("2026-03-01T00:00:00Z"),
                 _count: counts,
               },
-            ],
+            ];
+      },
     },
   },
 }));
@@ -45,7 +49,10 @@ vi.mock("@/lib/seo-metrics", async (importOriginal) => {
   };
 });
 vi.mock("next/navigation", () => ({
-  redirect: vi.fn(),
+  // Like Next's redirect, this one ends the render.
+  redirect: vi.fn((to: string) => {
+    throw new Error(`redirect:${to}`);
+  }),
   useRouter: () => ({ push: vi.fn(), refresh: vi.fn() }),
   usePathname: () => "/",
 }));
@@ -117,3 +124,22 @@ describe("All sites keyword-vs-page gates", () => {
     expect(html).not.toContain("Sync GSC data");
   });
 });
+
+describe("All sites scoping", () => {
+  it("lists only the signed-in user's sites", async () => {
+    findMany.mockClear();
+    await render({ keywords: 0, pages: 0, crawls: 0 });
+    expect(findMany).toHaveBeenCalledWith(expect.objectContaining({ where: { userId: "user-1" } }));
+  });
+
+  // Prisma drops a filter whose value is undefined, so a query with session?.user?.id would list every site.
+  it.each([null, {}, { user: null }, { user: {} }, { user: { id: "" } }, { user: { email: "a@b.example" } }])(
+    "sends session %j to login and runs no query",
+    async (session) => {
+      findMany.mockClear();
+      auth.mockResolvedValueOnce(session);
+      await expect(AllSitesPage()).rejects.toThrow("redirect:/login");
+      expect(findMany).not.toHaveBeenCalled();
+    }
+  );
+});
```

**File**: `app/(dashboard)/sites/page.tsx` (modified, +6/-1)
```diff
@@ -1,4 +1,5 @@
 import Link from "next/link";
+import { redirect } from "next/navigation";
 import { auth } from "@/lib/auth";
 import { db } from "@/lib/db";
 import { getSitePeriodMetrics, formatCompact } from "@/lib/seo-metrics";
@@ -19,9 +20,13 @@ export const metadata: Metadata = { title: "All sites" };
 /** The home: onboarding, then every site over the period of the header (lib/period.ts). */
 export default async function AllSitesPage() {
   const session = await auth();
+  // Prisma drops a filter whose value is undefined: without a user id this
+  // query would list every site on the server.
+  const userId = session?.user?.id;
+  if (!userId) redirect("/login");
 
   const sites = await db.site.findMany({
-    where: { userId: session?.user?.id },
+    where: { userId },
     select: {
       id: true,
       domain: true,
```

**File**: `app/api/alerts/route.test.ts` (added, +97/-0)
```diff
@@ -0,0 +1,97 @@
+import { beforeEach, describe, expect, it, vi } from "vitest";
+
+// "Evaluate now" on a site page checks that site, through the per-site job the scheduler queues.
+// Nothing here evaluates every site of the account.
+
+const { db, auth, ensureDefaultAlerts, evaluateAlertsForUser, requestSiteJob, dispatchJob } = vi.hoisted(() => ({
+  db: { site: { findUnique: vi.fn() }, alert: { findMany: vi.fn() } },
+  auth: vi.fn(),
+  ensureDefaultAlerts: vi.fn(async () => undefined),
+  evaluateAlertsForUser: vi.fn(async () => []),
+  requestSiteJob: vi.fn(async () => ({ job: { id: "job-1", status: "QUEUED" }, created: true })),
+  dispatchJob: vi.fn(),
+}));
+
+vi.mock("@/lib/db", () => ({ db }));
+vi.mock("@/lib/auth", () => ({ auth }));
+vi.mock("@/lib/alerts/evaluate", () => ({ ensureDefaultAlerts, evaluateAlertsForUser }));
+vi.mock("@/lib/jobs/site-jobs", () => ({ requestSiteJob }));
+vi.mock("@/lib/jobs/dispatch", () => ({ dispatchJob }));
+
+import { ALERTS_EVALUATE_JOB } from "@/lib/jobs/handlers";
+import { POST } from "./route";
+
+function post(body: unknown) {
+  return POST(
+    new Request("http://localhost/api/alerts", {
+      method: "POST",
+      headers: { "Content-Type": "application/json" },
+      body: typeof body === "string" ? body : JSON.stringify(body),
+    })
+  );
+}
+
+beforeEach(() => {
+  vi.clearAllMocks();
+  auth.mockResolvedValue({ user: { id: "user-1" } });
+  db.site.findUnique.mockImplementation(async ({ where }: { where: { id: string } }) =>
+    where.id === "site-1" ? { userId: "user-1" } : where.id === "site-other" ? { userId: "user-2" } : null
+  );
+});
+
+describe("POST /api/alerts", () => {
+  it("queues the per-site evaluation job for an owned site and answers 202", async () => {
+    const res = await post({ action: "evaluate", siteId: "site-1" });
+    expect(res.status).toBe(202);
+    expect(await res.json()).toEqual({ jobId: "job-1", status: "QUEUED" });
+    expect(requestSiteJob).toHaveBeenCalledWith(db, { type: ALERTS_EVALUATE_JOB, siteId: "site-1", source: "manual" });
+    expect(dispatchJob).toHaveBeenCalledWith(db, { id: "job-1", status: "QUEUED" });
+    // A site without rules gets the defaults before the check.
+    expect(ensureDefaultAlerts).toHaveBeenCalledWith("user-1", "site-1");
+    expect(evaluateAlertsForUser).not.toHaveBeenCalled();
+  });
+
+  it("says when an evaluation of the site is already queued", async () => {
+    requestSiteJob.mockResolvedValueOnce({ job: { id: "job-0", status: "RUNNING" }, created: false });
+    const res = await post({ action: "evaluate", siteId: "site-1" });
+    expect(await res.json()).toEqual({ jobId: "job-0", status: "RUNNING", alreadyActive: true });
+  });
+
+  it.each([
+    ["no site id", { action: "evaluate" }],
+    ["an empty site id", { action: "evaluate", siteId: "  " }],
+    ["a site id that is not a string", { action: "evaluate", siteId: 7 }],
+    ["no action", { siteId: "site-1" }],
+    ["an unknown action", { action: "evaluate-all", siteId: "site-1" }],
+    ["a body that is not an object", "[]"],
+    ["a body that is not JSON", "not json"],
+  ])("answers 400 to %s and evaluates nothing", async (_, body) => {
+    const res = await post(body);
+    expect(res.status).toBe(400);
+    expect(requestSiteJob).not.toHaveBeenCalled();
+    expect(evaluateAlertsForUser).not.toHaveBeenCalled();
+    expect(ensureDefaultAlerts).not.toHaveBeenCalled();
+  });
+
+  it("answers 404 for a site of another user or no site", async () => {
+    for (const siteId of ["site-other", "site-missing"]) {
+      const res = await post({ action: "evaluate", siteId });
+      expect(res.status).toBe(404);
+    }
+    expect(requestSiteJob).not.toHaveBeenCalled();
+    expect(ensureDefaultAlerts).not.toHaveBeenCalled();
+  });
+
+  it("answers 401 without a user id", async () => {
+    auth.mockResolvedValueOnce({ user: {} });
+    expect((await post({ action: "evaluate", siteId: "site-1" })).status).toBe(401);
+    expect(db.site.findUnique).not.toHaveBeenCalled();
+  });
+
+  it("adds the default alerts with ensure and queues nothing", async () => {
+    const res = await post({ action: "ensure", siteId: "site-1" });
+    expect(res.status).toBe(200);
+    expect(ensureDefaultAlerts).toHaveBeenCalledWith("user-1", "site-1");
+    expect(requestSiteJob).not.toHaveBeenCalled();
+  });
+});
```

#### Recent Merged Pull Requests:
- **PR #126** (2026-12-14): GSC data you can trust: property totals, coverage, one calendar (OSS-R2) (@m1kedigital)
- **PR #125** (2026-12-14): Honest numbers: alerts, scoping, backlinks, health (OSS-R1) (@m1kedigital)
- **PR #124** (2026-12-10): crawlseo.cloud hints: one switch for all, empty-state line, start log line, docs (@m1kedigital)
- **PR #123** (2026-12-10): Google AI Overviews and AI Mode data from the Search Console API (@m1kedigital)
- **PR #121** (2026-12-08): Keyboard, focus and contrast fixes, page titles, axe checks in CI (@m1kedigital)
- **PR #120** (2026-12-08): feat: index status history per URL, shown on Pages, read through /api/v1 and the MCP (@rafaferreira)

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

## X. GSC data you can trust: property totals, coverage, one calendar (OSS-R2)

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in crawlseo/crawlseo. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `23cd92a3`: GSC data you can trust: property totals, coverage, one calendar (OSS-R2). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
### Fixed

- **Search Console numbers you can trust.** The clicks, impressions,
  position and CTR cards, the traffic chart and the `/api/v1` and MCP
  overview now read Google's property totals per day (dimensions `date`
  only) from a new `GscDailyTotal` table, instead of adding up Page rows
  that one 25,000-row request had cut short on larger sites. Page and
  keyword detail is fetched one day at a time with pagination; a day that
  reaches Google's 50,000 rows a day is marked truncated. Every sync leaves a
  `GscImport` record (range, status, counts). A row that cannot be saved no
  longer ends in "success": the sync says how many days it imported, how
  many were truncated, or which days it could not save and why, and a day
  is only replaced once its new rows are all in. A change is shown only when
  the period before is fully covered; otherwise the card says "No previous
  period yet" (or "New traffic" when that period was a verified zero), so a
  first sync no longer shows +100%. "Today" is resolved in Pacific time,
  Google's calendar for Search Console days, and the dashboard, chart, rank
  history and `/api/v1` all use the same ranges, ending on the last complete
  Goog
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `23cd92a3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
