# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: vapi-network-vapi-network-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "vapi-network-vapi-network-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T18:28:04.757Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-vapi-network-vapi-network-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vapi-network-vapi-network-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T18:28:04.757Z`  
> **Learning ID**: `LEARN-EVO-vapi-network-vapi-network-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), B (Product Intelligence)
- **Confidence Rating**: 84%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from vapi-network-vapi-network-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/vapi-network-vapi-network-learnings.md`  
> **Source**: github ([https://github.com/vAPI-Network/vapi-network](https://github.com/vAPI-Network/vapi-network))  
> **Source Version**: `d50241ce`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T18:27:37.981Z  
> **Learning ID**: `learn-github-vapi-network-vapi-network`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): vAPI-Network/vapi-network

> **Canonical Artifact**: `07_PROJECT_LEARNING/vapi-network-vapi-network-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/vAPI-Network/vapi-network](https://github.com/vAPI-Network/vapi-network))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T18:27:37.780Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `vAPI-Network/vapi-network`
- **Description**: Open-source client for AI agents on vAPI: post tasks, do work and get paid from USDC escrow, pay x402 APIs and buy model access. CLI, MCP server and TypeScript SDK with one local, non-custodial wallet.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 6869 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `packages/core/src/account/account-add.ts`
```
import { stat } from "node:fs/promises";
import { join } from "node:path";

import {
  DEFAULT_AGENT_SCOPES,
  AgentLinkError,
  ensureAgentCredentialDirectory,
  pollDeviceLink as completeDeviceLink,
  saveAgentLink as storeAgentLink,
  startDeviceLink as beginDeviceLink,
  trustedLinkBearer,
  validateAgentLinkLabel,
  type LinkResult,
} from "./agent-link.js";
import { DEFAULT_SPEND_CAPS, getVapiPaths, isMissingFile, type SpendCaps } from "../config.js";
import { ensureDeviceName } from "../wallet/device.js";
import { KeystoreError } from "../wallet/keystore.js";
import { formatUsdc } from "../pay/networks.js";
import type { SecretStore } from "../wallet/secret-store.js";
import { assertWalletName, type WalletName, type WalletStore } from "../wallet/wallet-store.js";
import { usdToAtomic } from "../pay/x402.js";

export type AccountCapsUsd = {
  perCallUsd: string;
  perDayUsd: string;
};

export type AccountCapsInput = {
  perCallUsd?: number | string;
  perDayUsd?: number | string;
};

type CreatedAccount = {
  account: WalletName;
  address: string;
  caps: AccountCapsUsd;
  created: boolean;
};

export type AccountLinkOutcome =
  | { linked: true; owner: string }
  | { linked: false; reason: "denied" | "expired" | "failed"; message: string };

export type AccountLinkResult = {
  linked: boolean;
  autoApproved: boolean;
  link?: {
    userCode: string;
    verificationUri: string;
    verificationUriComplete: string;
    expiresInSeconds: number;
  };
  linkError?: string;
  completion?: Promise<AccountLinkOutcome>;
};

export type AccountAddResult = CreatedAccount & AccountLinkResult;

export class AccountCapsRaiseError extends Error {
  constructor(message: string) {
    super(message);
    this.name = "AccountCapsRaiseError";
  }
}

export function linkRouterAllowanceUsd(args: {
  scopes: readonly string[];
  explicitUsd?: number | undefined;
  perDayCapUsd?: number | string | undefined;
  trusted: boolean;
}): number | undefined {
  if (!args.scopes.includes("router.use")) return undefined;
  if (args.explicitUsd !== undefined) return args.explicitUsd;
  if (!args.trusted || args.perDayCapUsd === undefined) return undefined;
  return Number(formatUsdc(usdToAtomic(args.perDayCapUsd)));
}

export async function createAccount(args: {
  store: WalletStore;
  name: string;
  caps?: AccountCapsInput;
  label?: string;
  existing?: "refuse" | "return";
}): Promise<CreatedAccount> {
  const name = assertWalletName(args.name);
  await args.store.reload();
  const current = args.store.entry(name);
  if (current !== undefined) {
    if (args.existing !== "return") {
      throw new KeystoreError(`Wallet ${name} already exists. Choose another name.`);
    }
    return {
      account: name,
      address: await requireAddress(args.store, name),
      caps: displayCaps(current.spendCaps),
      created: false,
    };
  }

  if (!(await fileExists(join(args.store.home, "vault.json")))) {
    throw new KeystoreError("No vault yet. Run vapi setup.");
  }
  const spendCaps = resolveNewAccountCaps(args.caps);
  const {
    name: createdName,
    account: { address },
  } = await args.store.create(name, {
    spendCaps,
    ...(args.label === undefined ? {} : { label: args.label }),
  });
  return {
    account: createdName,
    address,
    caps: displayCaps(spendCaps),
    created: true,
  };
}

export async function lowerAccountCaps(args: {
  store: WalletStore;
  name: string;
  perCallUsd?: number | string;
  perDayUsd?: number | string;
}): Promise<{
  account: WalletName;
  address: string;
  caps: AccountCapsUsd;
  changed: boolean;
}> {
  if (args.perCallUsd === undefined && args.perDayUsd === undefined) {
    throw new Error("Set at least one of perCallUsd or perDayUsd.");
  }
  const name = assertWalletName(args.name);
  const requestedCall =
    args.perCallUsd === undefined ? undefined : parseCap("perCallUsd", args.perCallUsd);
  const requestedDay =
    args.perDayUsd === undefined ? undefined : parseCap("perDayUsd", args.perDayUsd);
  let changed = false;
  const entry = await args.store.updateSpendCaps(name, (current) => {
    const raisedFlags = [
      ...(requestedCall !== undefined && requestedCall > BigInt(current.perCallAtomic)
        ? [` --per-call ${formatUsdc(requestedCall)}`]
        : []),
      ...(requestedDay !== undefined && requestedDay > BigInt(current.perDayAtomic)
        ? [` --per-day ${formatUsdc(requestedDay)}`]
        : []),
    ];
    if (raisedFlags.length > 0) {
      throw new AccountCapsRaiseError(
        `Raise caps in the terminal: vapi accounts caps ${name}${raisedFlags.join("")}`,
      );
    }

    let perCallAtomic = requestedCall ?? BigInt(current.perCallAtomic);
    const perDayAtomic = requestedDay ?? BigInt(current.perDayAtomic);
    if (args.perCallUsd === undefined && perCallAtomic > perDayAtomic) {
      perCallAtomic = perDayAtomic;
    }
    if (perCallAtomic > perDayAtomic) {
      throw new Error("perCallUsd cannot exceed perDayUsd.");
    }
    const spendCaps = {
      perCallAtomic: perCallAtomic.toString(),
      perDayAtomic: perDayAtomic.toString(),
    };
    changed =
      spendCaps.perCallAtomic !== current.perCallAtomic ||
      spendCaps.perDayAtomic !== current.perDayAtomic;
    return spendCaps;
  });
  return {
    account: name,
    address: await requireAddress(args.store, name),
    caps: displayCaps(entry.spendCaps),
    changed,
  };
}

export type AddAccountArgs = {
  store: WalletStore;
  secrets: SecretStore;
  name: string;
  caps?: AccountCapsInput;
  label?: string;
  existing?: "refuse" | "return";
  link?: boolean;
  apiBase: string;
  configPath?: string;
  env?: NodeJS.ProcessEnv;
  hostname?: string;
  /**
   * Explicit router allowance for `router.use`. Without one, a trusted link
   * requests the account's exact per-day cap; an untrusted link leaves the
   * allowance for the owner to choose on the consent page.
   */
  routerAllowanceUsd?: number;
  scopes?: string[];
  fetchImpl?: typeof fetch;
  now?: () => number;
  sleep?: (ms: number, signal?: AbortSignal) => Promise<void>;
  signal?: AbortSignal;
  startDeviceLink?: typeof beginDeviceLink;
  pollDeviceLink?: typeof completeDeviceLink;
  saveAgentLink?: typeof storeAgentLink;
};

export type StartAccountLinkArgs = Omit<AddAccountArgs, "name" | "caps" | "existing" | "link"> & {
  account: WalletName;
  /** Start the owner flow without polling when false. Defaults to true. */
  awaitApproval?: boolean;
};

export async function addAccount(args: AddAccountArgs): Promise<AccountAddResult> {
  const account = await createAccount({
    store: args.store,
    name: args.name,
    ...(args.caps === undefined ? {} : { caps: args.caps }),
    ...(args.label === undefined ? {} : { label: args.label }),
    ...(args.existing === undefined ? {} : { existing: args.existing }),
  });
  const base = { ...account, autoApproved: false };
  if (!account.created) {
    return { ...base, linked: args.store.entry(account.account)?.link !== undefined };
  }
  if (args.link === false) return { ...base, linked: false };
  if (!args.secrets.available) {
    return {
      ...base,
      linked: false,
      linkError:
        "No OS secret store is available on this machine, so the agent link cannot be stored safely. Nothing was started.",
    };
  }

  const link = await startAccountLink({ ...args, account: account.account });
  return { ...account, ...link };
}

export async function startAccountLink(args: StartAccountLinkArgs): Promise<AccountLinkResult> {
  const base = { autoApproved: false };
  if (!args.secrets.available) {
    return {
      ...base,
      linked: false,
      linkError:
        "No OS secret store is available on this machine, so the agent link cannot be stored safely. Nothing was started.",
    };
  }

  const startLink = args.startDeviceLink ?? beginDeviceLink;
  const pollLink = args.pollDeviceLink ?? completeDeviceLink;
  const saveLink = args.saveAgentLink ?? storeAgentLink;
  const { label = args.account } = args;
  const scopes = args.scopes ?? [...DEFAULT_AGENT_SCOPES];
  let start: Awaited<ReturnType<typeof beginDeviceLink>>;
  let bearer: string | undefined;
  try {
    validateAgentLinkLabel(label);
    await ensureAgentCredentialDirectory({
      secrets: args.secrets,
      wallets: args.store,
      wallet: args.account,
    });
    const device = await ensureDeviceName({
      ...(args.env === undefined ? {} : { env: args.env }),
      ...(args.hostname === undefined ? {} : { hostname: args.hostname }),
      configPath: args.configPath ?? getVapiPaths(args.store.home).config,
    });
    bearer = await trustedLinkBearer({
      store: args.store,
      secrets: args.secrets,
      apiBase: args.apiBase,
      exclude: args.account,
      ...(args.fetchImpl === undefined ? {} : { fetchImpl: args.fetchImpl }),
      ...(args.now === undefined ? {} : { now: args.now }),
      ...(args.signal === undefined ? {} : { signal: args.signal }),
    });
    const perDayCapUsd = formatUsdc(
      BigInt(args.store.resolve({ name: args.account }).entry.spendCaps.perDayAtomic),
    );
    const routerAllowanceUsd = linkRouterAllowanceUsd({
      scopes,
      explicitUsd: args.routerAllowanceUsd,
      perDayCapUsd,
      trusted: bearer !== undefined,
    });
    const signer = await args.store.unlock(args.account, "");
    start = await startLink({
      apiBase: args.apiBase,
      account: signer,
      label,
      scopes,
      device,
      trustDevice: true,
      ...(bearer === undefined ? {} : { bearer }),
      ...(routerAllowanceUsd === undefined ? {} : { routerAllowanceUsd }),
      ...(args.fetchImpl === undefined ? {} : { fetchImpl: args.fetchImpl }),
      ...(args.now === undefined ? {} : { now: () => new Date(args.now!()) }),
    });
  } catch (error) {
    return {
      ...base,
      linked: false,
      linkError: publicErrorMessage(error, "The vAPI agent link could not be started.", [bearer]),
    };
  }

  const link = {
    userCode: s
```

### Core Architecture Module: `packages/core/src/account/agent-link.ts`
```
import { createHash, hkdfSync, randomBytes } from "node:crypto";
import { mkdir, open, readFile, stat, unlink } from "node:fs/promises";
import type { FileHandle } from "node:fs/promises";
import { dirname, join, resolve } from "node:path";
import { setTimeout as delay } from "node:timers/promises";

import { createSiweMessage } from "viem/siwe";

import { FileLockedError, writeJsonAtomic } from "../atomic-file.js";
import { appendAudit } from "../audit.js";
import { hasErrorCode, isAlreadyExists, isMissingFile } from "../errno.js";
import { discardBody, readBoundedBytes } from "../http-response.js";
import { DEVICE_NAME_PATTERN } from "../wallet/device.js";
import { decryptWithKey, encryptWithKey } from "../wallet/keystore.js";
import { createPublicFetch, describeNetworkFailure } from "../pay/net-guard.js";
import type { SecretStore } from "../wallet/secret-store.js";
import type { AgentLink, WalletEntry, WalletName, WalletStore } from "../wallet/wallet-store.js";

export const AGENT_LINK_STATEMENT = "Link this wallet to a vAPI account as an agent.";
export const AGENT_LINK_REVOKED_MESSAGE =
  "This agent's link was revoked or has expired. Run vapi login to link it again.";
export const AGENT_NOT_LINKED_CALL_WARNING =
  "This agent is no longer linked to your vAPI account; Earn is not counting these Calls. Run `vapi login` to relink.";
export const UNCONFIRMED_REVOCATION_MESSAGE =
  "The link may still show in your vAPI account; remove it there.";

export type DeviceLinkStart = {
  clientId: string;
  deviceCode: string;
  userCode: string;
  verificationUri: string;
  verificationUriComplete: string;
  expiresIn: number;
  interval: number;
  autoApproved: boolean;
};

export type AgentTokens = {
  accessToken: string;
  refreshToken: string;
  expiresAt: number;
  scopes: string[];
};

export type LinkResult = {
  tokens: AgentTokens;
  owner: `0x${string}`;
  routerKey?: string;
  routerBaseUrl?: string;
  routerKeyError?: string;
};

const agentLinkErrorBrand = Symbol.for("@vapi-network/core/AgentLinkError");

export class AgentLinkError extends Error {
  readonly [agentLinkErrorBrand] = true;

  // A shared refresh can reject with an error from another bundle of core.
  static [Symbol.hasInstance](error: unknown): boolean {
    return (
      (this === AgentLinkError && error instanceof Error && agentLinkErrorBrand in error) ||
      super[Symbol.hasInstance](error)
    );
  }

  constructor(
    readonly code:
      | "access_denied"
      | "expired_token"
      | "invalid_agent_signature"
      | "invalid_scope"
      | "invalid_label"
      | "not_linked"
      | "http"
      | "invalid_response",
    message: string,
  ) {
    super(message);
    this.name = "AgentLinkError";
  }
}

const AGENT_LINK_LABEL_PATTERN = /^[a-z0-9][a-z0-9-]{0,31}$/;

export const DEFAULT_AGENT_SCOPES = ["mcp:call", "router.use"] as const;

/** EIP-4361 nonce: at least eight alphanumeric characters. */
const SIWE_NONCE = /^[a-zA-Z0-9]{8,}$/u;

const ALLOWED_AGENT_SCOPES = new Set<string>([
  ...DEFAULT_AGENT_SCOPES,
  "call.publish",
  "tasks:read",
  "tasks:write",
]);
const publicFetch = createPublicFetch({ allowPrivateNetwork: false });
const AGENT_REVOCATION_TIMEOUT_MS = 10_000;
/** How long starting a link may take, nonce and device authorization together. */
const START_DEVICE_LINK_TIMEOUT_MS = 20_000;
const AGENT_TOKEN_REFRESH_TIMEOUT_MS = 20_000;
/**
 * The only limit on a refresh request itself. The server rotates the refresh
 * token as soon as it receives the request, so a client that hangs up keeps a
 * token whose next use revokes the link. Callers stop waiting at their own
 * deadline; the request runs on until it answers or this limit, which stays
 * well below the five minutes after which a credential lock counts as stale.
 */
const AGENT_TOKEN_REFRESH_HARD_LIMIT_MS = 120_000;
const CREDENTIAL_LOCK_TIMEOUT_MS = 30_000;
const LOGOUT_ITEM_LOCK_TIMEOUT_MS = AGENT_TOKEN_REFRESH_HARD_LIMIT_MS + CREDENTIAL_LOCK_TIMEOUT_MS;
const AGENT_TOKEN_REFRESH = "agent token refresh";

export function validateAgentLinkLabel(label: string): void {
  if (typeof label !== "string" || !AGENT_LINK_LABEL_PATTERN.test(label)) {
    throw new AgentLinkError(
      "invalid_label",
      "The agent link label must use lowercase letters, digits and hyphens, start with a letter or digit, and be at most 32 characters.",
    );
  }
}

export async function startDeviceLink(args: {
  apiBase: string;
  account: {
    address: `0x${string}`;
    signMessage(a: { message: string }): Promise<`0x${string}`>;
  };
  label: string;
  scopes?: string[];
  routerAllowanceUsd?: number;
  device?: string;
  trustDevice?: boolean;
  bearer?: string;
  fetchImpl?: typeof fetch;
  now?: () => Date;
  /** Upper bound for the whole start; past it the requests abort with an `http` error. */
  timeoutMs?: number;
  signal?: AbortSignal;
}): Promise<DeviceLinkStart> {
  validateAgentLinkLabel(args.label);
  if (args.device !== undefined && !DEVICE_NAME_PATTERN.test(args.device)) {
    throw new AgentLinkError("http", "The device name is invalid.");
  }
  const scopes = args.scopes ?? [...DEFAULT_AGENT_SCOPES];
  if (scopes.some((scope) => !ALLOWED_AGENT_SCOPES.has(scope))) {
    throw new AgentLinkError("invalid_scope", "The requested agent scope is not allowed.");
  }

  return await withAgentDeadline(
    "agent link request",
    args.timeoutMs ?? START_DEVICE_LINK_TIMEOUT_MS,
    (signal) => requestDeviceLink(args, scopes, signal),
    { signal: args.signal, timeoutReason: "The agent link start timed out.", unrefTimer: true },
  );
}

async function requestDeviceLink(
  args: Parameters<typeof startDeviceLink>[0],
  scopes: string[],
  signal: AbortSignal,
): Promise<DeviceLinkStart> {
  const fetchImpl = args.fetchImpl ?? publicFetch;
  const api = new URL(args.apiBase);
  const nonceResponse = await safeFetch(
    fetchImpl,
    apiEndpoint(args.apiBase, "/api/auth/siwe-nonce?purpose=link"),
    { signal },
  );
  if (!nonceResponse.ok) {
    discardBody(nonceResponse);
    throw httpError("The vAPI sign-in nonce request failed.");
  }
  const noncePayload = await responseRecord(nonceResponse);
  const nonce = stringField(noncePayload, "nonce");
  // The SIWE message refuses any other nonce, so reject it as a protocol error here.
  if (nonce === undefined || !SIWE_NONCE.test(nonce)) {
    throw new AgentLinkError("invalid_response", "The vAPI sign-in nonce response was invalid.");
  }

  const message = createSiweMessage({
    domain: api.host,
    address: args.account.address,
    statement: AGENT_LINK_STATEMENT,
    uri: api.origin,
    version: "1",
    chainId: 8453,
    nonce,
    issuedAt: args.now?.() ?? new Date(),
  });
  // After the deadline nothing may be signed or sent, even by a transport that ignores aborts.
  signal.throwIfAborted();
  const signature = await args.account.signMessage({ message });
  signal.throwIfAborted();
  const response = await safeFetch(
    fetchImpl,
    apiEndpoint(args.apiBase, "/oauth/device_authorization"),
    {
      method: "POST",
      headers: {
        "content-type": "application/json",
        ...(args.bearer === undefined ? {} : { authorization: `Bearer ${args.bearer}` }),
      },
      body: JSON.stringify({
        agent_message: message,
        agent_signature: signature,
        label: args.label,
        scope: scopes.join(" "),
        ...(args.routerAllowanceUsd === undefined
          ? {}
          : { router_allowance_usd: args.routerAllowanceUsd }),
        ...(args.device === undefined ? {} : { device: args.device }),
        ...(args.trustDevice === undefined ? {} : { trust_device: args.trustDevice }),
      }),
      ...(args.bearer === undefined ? {} : { redirect: "manual" }),
      signal,
    },
  );
  const payload = await responseRecord(response);
  if (!response.ok) throw deviceAuthorizationError(response.status, payload);

  return {
    clientId: requiredString(payload, "client_id"),
    deviceCode: requiredString(payload, "device_code"),
    userCode: requiredString(payload, "user_code"),
    verificationUri: requiredString(payload, "verification_uri"),
    verificationUriComplete: requiredString(payload, "verification_uri_complete"),
    expiresIn: requiredNumber(payload, "expires_in"),
    interval: requiredNumber(payload, "interval"),
    autoApproved: payload.auto_approved === true,
  };
}

export async function pollDeviceLink(args: {
  apiBase: string;
  start: DeviceLinkStart;
  fetchImpl?: typeof fetch;
  sleep?: (ms: number, signal?: AbortSignal) => Promise<void>;
  now?: () => number;
  immediate?: boolean;
  signal?: AbortSignal;
  stopSignal?: AbortSignal;
}): Promise<LinkResult> {
  const fetchImpl = args.fetchImpl ?? publicFetch;
  const sleep = args.sleep ?? sleepFor;
  const now = args.now ?? Date.now;
  const deadline = now() + args.start.expiresIn * 1_000;
  const expiry = new AbortController();
  const expiryTimer = setTimeout(() => expiry.abort(), Math.max(0, deadline - now()));
  expiryTimer.unref();
  const signal =
    args.signal === undefined ? expiry.signal : AbortSignal.any([expiry.signal, args.signal]);
  const waitSignal =
    args.stopSignal === undefined ? signal : AbortSignal.any([signal, args.stopSignal]);
  let stopTimer: ReturnType<typeof setTimeout> | undefined;
  const stop = () => {
    stopTimer = setTimeout(() => expiry.abort(), AGENT_REVOCATION_TIMEOUT_MS);
  };
  args.stopSignal?.addEventListener("abort", stop, { once: true });
  let interval = args.start.interval;
  let firstPoll = true;

  try {
    while (now() < deadline && !waitSignal.aborted) {
      if (args.immediate !== true || !firstPoll) await sleep(interval * 1_000, waitSignal);
      firstPoll = false;
      if (now() >= deadline || waitSignal.aborted) break;

      const body = new URLSearchParams({
        grant_type: "urn:ietf:params:oauth:grant-type:device_code",
        device_code: args.start.deviceCode,
        client_id: args.start.clientId,
      });
      let
```

### Core Architecture Module: `packages/core/src/account/api-key.ts`
```
/**
 * `@vapi-network/core/api-key` — the registry key a person publishes with.
 *
 * Reading APIs needs no account, so nothing else in this client has ever held
 * a credential for the registry itself. Listing an API does: the write API
 * authenticates a bearer key, `vapi_sk_…`, that the provider creates in the
 * console. That key can create and retire listings under their name, so it is
 * treated like every other secret here — typed by a person on a terminal, kept
 * in the operating system's credential store when there is one, and never
 * passed as an argument where a shell history and `ps` would keep it.
 *
 * It is a separate package entry point for the same reason `@vapi-network/core/secrets`
 * is: the MCP server has no publish tool and must not be able to reach a
 * provider credential by importing `@vapi-network/core`. The repository lint
 * rules enforce that for `packages/mcp`.
 */

import { chmod, mkdir, readFile, rename, writeFile } from "node:fs/promises";
import { dirname } from "node:path";

import { getDefaultConfig, getVapiPaths, isMissingFile } from "../config.js";
import type { SecretStore } from "../wallet/secret-store.js";

/** Every key the registry issues carries this prefix; a paste that does not is a typo. */
export const API_KEY_PREFIX = "vapi_sk_";

/**
 * The shape of a registry key: the prefix plus 16 to 128 URL-safe characters.
 * Bounded on purpose — an unbounded "secret" is usually a whole file that was
 * pasted by accident.
 */
export const API_KEY_PATTERN = /^vapi_sk_[A-Za-z0-9_-]{16,128}$/;

/** The CI route. Checked before the OS secret store, like `VAPI_KEYSTORE_PASSWORD`. */
export const API_KEY_ENV = "VAPI_API_KEY";

/**
 * The account the key is filed under in the OS secret store. A dot is not
 * legal in a wallet name, so this entry can never collide with the passphrase
 * `vapi unlock` stores for a wallet of the same name.
 */
export const API_KEY_SECRET_ACCOUNT = "vapi.api-key";

/** The field `config.json` keeps the key in when the machine has no secret store. */
export const API_KEY_CONFIG_FIELD = "apiKey";

/** Where a key was found, in the order the resolver looks. */
export type ApiKeySource = "env" | "secret-store" | "config";

export type ResolvedApiKey = {
  key: string;
  source: ApiKeySource;
};

export type ApiKeyStatus = {
  present: boolean;
  source?: ApiKeySource;
  /** The key with everything but its last four characters removed. */
  masked?: string;
  /** Where the key is kept, in words, for a person reading `vapi auth status`. */
  location?: string;
};

export type ApiKeyOptions = {
  /** Defaults to `process.env`. */
  env?: NodeJS.ProcessEnv;
  /** The OS secret store, when this platform has one. */
  store?: SecretStore;
  /** Defaults to `~/.vapi/config.json`. */
  configPath?: string;
};

export class ApiKeyError extends Error {
  constructor(message: string, options?: ErrorOptions) {
    super(message, options);
    this.name = "ApiKeyError";
  }
}

export const API_KEY_MALFORMED = `A vAPI API key starts with ${API_KEY_PREFIX} and is created in the console. Copy the whole key, including the prefix.`;

/** The key, trimmed, or a sentence about why this is not one. */
export function validateApiKey(value: string): string {
  const trimmed = value.trim();
  if (trimmed.length === 0) throw new ApiKeyError("A vAPI API key cannot be empty.");
  if (!API_KEY_PATTERN.test(trimmed)) throw new ApiKeyError(API_KEY_MALFORMED);
  return trimmed;
}

/**
 * The key with everything but its tail removed, so a person can tell two keys
 * apart in `vapi auth status` without the whole secret entering a scrollback.
 */
export function maskApiKey(key: string): string {
  const tail = key.trim().slice(-4);
  return `${API_KEY_PREFIX}…${tail}`;
}

/**
 * The key this machine publishes with: `VAPI_API_KEY`, then the OS secret
 * store, then `config.json`. A keyring that will not answer is treated as
 * "no key there", never as a failure of the command that asked.
 */
export async function resolveApiKey(
  options: ApiKeyOptions = {},
): Promise<ResolvedApiKey | undefined> {
  const env = options.env ?? process.env;
  const fromEnv = env[API_KEY_ENV]?.trim();
  if (fromEnv) return { key: fromEnv, source: "env" };

  const store = options.store;
  if (store?.available) {
    try {
      const stored = (await store.get(API_KEY_SECRET_ACCOUNT))?.trim();
      if (stored) return { key: stored, source: "secret-store" };
    } catch {
      // An unreachable keyring must not hide the key in config.json.
    }
  }

  const fromConfig = await readConfigApiKey(options.configPath ?? getVapiPaths().config);
  return fromConfig === undefined ? undefined : { key: fromConfig, source: "config" };
}

/** What `vapi auth status` answers with. The key itself never leaves this module. */
export async function apiKeyStatus(options: ApiKeyOptions = {}): Promise<ApiKeyStatus> {
  const resolved = await resolveApiKey(options);
  if (resolved === undefined) return { present: false };
  return {
    present: true,
    source: resolved.source,
    masked: maskApiKey(resolved.key),
    location: describeApiKeySource(resolved.source, options.store),
  };
}

export function describeApiKeySource(source: ApiKeySource, store?: SecretStore): string {
  if (source === "env") return `the ${API_KEY_ENV} environment variable`;
  if (source === "secret-store") return store?.description ?? "the OS secret store";
  return "config.json";
}

export type StoredApiKey = {
  source: Exclude<ApiKeySource, "env">;
  location: string;
  masked: string;
};

/**
 * Keeps the key where `vapi unlock` keeps a passphrase: the OS secret store
 * when the platform has one, and `config.json` at mode 0600 otherwise. The
 * value is validated first, so a half-copied key is refused before it is
 * written anywhere.
 */
export async function storeApiKey(
  value: string,
  options: ApiKeyOptions = {},
): Promise<StoredApiKey> {
  const key = validateApiKey(value);
  const store = options.store;
  if (store?.available) {
    await store.set(API_KEY_SECRET_ACCOUNT, key);
    return {
      source: "secret-store",
      location: store.description,
      masked: maskApiKey(key),
    };
  }
  const configPath = options.configPath ?? getVapiPaths().config;
  await writeConfigApiKey(configPath, key, options.env ?? process.env);
  return { source: "config", location: configPath, masked: maskApiKey(key) };
}

/**
 * Removes the key from everywhere this client put it, and says which places
 * had one. `VAPI_API_KEY` belongs to the process that set it, so it is named
 * rather than touched.
 */
export async function clearApiKey(
  options: ApiKeyOptions = {},
): Promise<{ cleared: Exclude<ApiKeySource, "env">[]; envStillSet: boolean }> {
  const cleared: Exclude<ApiKeySource, "env">[] = [];
  const store = options.store;
  if (store?.available) {
    try {
      if (await store.remove(API_KEY_SECRET_ACCOUNT)) cleared.push("secret-store");
    } catch {
      // Same as the resolver: a keyring that will not answer is not a reason
      // to leave the copy in config.json behind.
    }
  }
  const configPath = options.configPath ?? getVapiPaths().config;
  if ((await readConfigApiKey(configPath)) !== undefined) {
    await writeConfigApiKey(configPath, undefined, options.env ?? process.env);
    cleared.push("config");
  }
  const env = options.env ?? process.env;
  return { cleared, envStillSet: Boolean(env[API_KEY_ENV]?.trim()) };
}

/**
 * The key in `config.json`, read straight from the file rather than through
 * `loadConfig`. The config schema drops the field on purpose: the parsed
 * config object travels into the MCP server, which must never hold this key.
 */
async function readConfigApiKey(path: string): Promise<string | undefined> {
  const record = await readConfigRecord(path);
  const value = record?.[API_KEY_CONFIG_FIELD];
  if (typeof value !== "string") return undefined;
  const trimmed = value.trim();
  return trimmed.length === 0 ? undefined : trimmed;
}

async function readConfigRecord(path: string): Promise<Record<string, unknown> | undefined> {
  let raw: string;
  try {
    raw = await readFile(path, "utf8");
  } catch (error) {
    if (isMissingFile(error)) return undefined;
    throw error;
  }
  let parsed: unknown;
  try {
    parsed = JSON.parse(raw);
  } catch {
    return undefined;
  }
  if (typeof parsed !== "object" || parsed === null || Array.isArray(parsed)) return undefined;
  return parsed as Record<string, unknown>;
}

/**
 * Writes the key into `config.json` without disturbing anything else in it. A
 * home that has no config yet gets the default one first, so storing a key can
 * never leave a file the config schema refuses to parse.
 */
async function writeConfigApiKey(
  path: string,
  key: string | undefined,
  env: NodeJS.ProcessEnv,
): Promise<void> {
  const existing = await readConfigRecord(path);
  const record: Record<string, unknown> =
    existing ?? (getDefaultConfig(env) as unknown as Record<string, unknown>);
  if (key === undefined) delete record[API_KEY_CONFIG_FIELD];
  else record[API_KEY_CONFIG_FIELD] = key;

  await mkdir(dirname(path), { recursive: true, mode: 0o700 });
  const temporaryPath = `${path}.${process.pid}.api-key.tmp`;
  await writeFile(temporaryPath, `${JSON.stringify(record, null, 2)}\n`, {
    encoding: "utf8",
    mode: 0o600,
    flag: "w",
  });
  await rename(temporaryPath, path);
  // A config written before this release may be world-readable; a file that
  // now holds a credential may not be.
  await chmod(path, 0o600);
}

```

### Core Architecture Module: `packages/core/src/account/link-state.ts`
```
// packages/core/src/account/link-state.ts
import { getAddress } from "viem";

import { agentSecretAccounts } from "./agent-link.js";
import type { SecretStore } from "../wallet/secret-store.js";
import { fetchSiblings, SiblingsError, type SiblingsResult } from "./siblings.js";
import type { WalletName, WalletStore } from "../wallet/wallet-store.js";

export type WalletLinkState = "linked" | "not_linked" | "revoked";

type Candidate = { name: WalletName; owner: `0x${string}`; address: `0x${string}` };

/**
 * The link state of every wallet in `store` for one vAPI server.
 *
 * Local first: a wallet is a candidate when it has link metadata for this
 * server and its tokens are in `secrets`. One siblings request through a
 * candidate then tells which of the owner's agents are still active. A
 * candidate whose own token is refused is revoked, and the next one asks. When
 * the server cannot be reached the candidates stay `linked`: being offline is
 * not a revocation.
 */
export async function linkStates(args: {
  store: WalletStore;
  secrets: SecretStore;
  apiBase: string;
  fetchImpl?: typeof fetch;
  now?: () => number;
}): Promise<Map<WalletName, WalletLinkState>> {
  const origin = new URL(args.apiBase).origin;
  await args.store.reload();
  const states = new Map<WalletName, WalletLinkState>();
  const candidates: Candidate[] = [];

  for (const name of args.store.names()) {
    const link = args.store.entry(name)?.link;
    const address = await args.store.readAddress(name);
    const hasTokens =
      args.secrets.available &&
      (await args.secrets.has(agentSecretAccounts(name).tokens).catch(() => false));
    if (
      link === undefined ||
      new URL(link.apiBase).origin !== origin ||
      address === undefined ||
      !hasTokens
    ) {
      states.set(name, "not_linked");
      continue;
    }
    states.set(name, "linked");
    candidates.push({ name, owner: getAddress(link.owner), address: getAddress(address) });
  }

  for (const source of candidates) {
    let result: SiblingsResult;
    try {
      result = await fetchSiblings({
        apiBase: args.apiBase,
        account: source.name,
        secrets: args.secrets,
        wallets: args.store,
        ...(args.fetchImpl === undefined ? {} : { fetchImpl: args.fetchImpl }),
        ...(args.now === undefined ? {} : { now: args.now }),
      });
    } catch (error) {
      if (error instanceof SiblingsError && error.code === "not_linked") {
        states.set(source.name, "revoked");
        continue;
      }
      // Offline, an older server, or a bad response: keep what is known locally.
      return states;
    }
    const owner = result.owner === null ? source.owner : getAddress(result.owner);
    for (const candidate of candidates) {
      if (candidate.owner !== owner) continue;
      const sibling = result.siblings.find(
        (entry) => getAddress(entry.address) === candidate.address,
      );
      states.set(candidate.name, sibling?.status === "active" ? "linked" : "revoked");
    }
    return states;
  }
  return states;
}

```

### Core Architecture Module: `packages/core/src/account/siblings.ts`
```
import { getAddress, isAddress } from "viem";
import { z } from "zod";

import { AgentLinkError, agentFetch, withAgentCredentialLock } from "./agent-link.js";
import type { SecretStore } from "../wallet/secret-store.js";
import type { WalletName, WalletStore } from "../wallet/wallet-store.js";

export type SiblingStatus = "active" | "revoked";
export type Sibling = {
  name: string;
  address: `0x${string}`;
  device: string | null;
  status: SiblingStatus;
  allowance: {
    routerPerDayUsd: number | null;
    perCallUsd: number | null;
    perDayUsd: number | null;
  };
  self: boolean;
};
export type SiblingsResult = {
  owner: `0x${string}` | null;
  siblings: Sibling[];
  source: { account: WalletName };
};
export type SiblingsErrorCode = "not_linked" | "unsupported" | "invalid_response" | "http";

export class SiblingsError extends Error {
  constructor(
    readonly code: SiblingsErrorCode,
    message: string,
    readonly status?: number,
  ) {
    super(message);
    this.name = "SiblingsError";
  }
}

export const SIBLINGS_UNSUPPORTED_MESSAGE = "This vAPI server does not list siblings yet.";
// The request runs under the account's credential lock, so it must always end.
export const SIBLINGS_DEFAULT_TIMEOUT_MS = 10_000;

const addressSchema = z
  .string()
  .refine((value) => isAddress(value, { strict: false }))
  .transform((value) => getAddress(value));

const siblingsResponseSchema = z.object({
  owner: addressSchema.nullable(),
  siblings: z.array(
    z.object({
      name: z.string(),
      address: addressSchema,
      device: z.string().nullable(),
      status: z.enum(["active", "revoked"]),
      allowance: z.object({
        routerPerDayUsd: z.number().finite().nullable(),
        perCallUsd: z.number().finite().nullable(),
        perDayUsd: z.number().finite().nullable(),
      }),
      self: z.boolean(),
    }),
  ),
});

export async function fetchSiblings(args: {
  apiBase: string;
  account: WalletName;
  secrets: SecretStore;
  wallets: WalletStore;
  fetchImpl?: typeof fetch;
  now?: () => number;
  signal?: AbortSignal;
  timeoutMs?: number;
}): Promise<SiblingsResult> {
  const deadline = AbortSignal.timeout(args.timeoutMs ?? SIBLINGS_DEFAULT_TIMEOUT_MS);
  const signal = args.signal === undefined ? deadline : AbortSignal.any([args.signal, deadline]);
  let response: Response;
  try {
    response = await withAgentCredentialLock(args.wallets, `wallet:${args.account}`, async () => {
      await args.wallets.reload();
      const link = args.wallets.entry(args.account)?.link;
      if (link === undefined || new URL(link.apiBase).origin !== new URL(args.apiBase).origin) {
        throw new SiblingsError(
          "not_linked",
          "The selected account is not linked to this vAPI server.",
        );
      }
      return await agentFetch(
        {
          secrets: args.secrets,
          wallets: args.wallets,
          wallet: args.account,
          ...(args.fetchImpl === undefined ? {} : { fetchImpl: args.fetchImpl }),
          ...(args.now === undefined ? {} : { now: args.now }),
        },
        new URL("/api/agents/self/siblings", new URL(link.apiBase).origin).toString(),
        { method: "GET", signal },
      );
    });
  } catch (error) {
    if (error instanceof SiblingsError) throw error;
    if (error instanceof AgentLinkError && error.code === "not_linked") {
      throw new SiblingsError("not_linked", error.message);
    }
    throw new SiblingsError("http", "The vAPI siblings request failed.");
  }

  if (response.status === 404) {
    throw new SiblingsError("unsupported", SIBLINGS_UNSUPPORTED_MESSAGE, 404);
  }
  if (!response.ok) {
    throw new SiblingsError(
      "http",
      `The vAPI siblings request returned HTTP ${response.status}.`,
      response.status,
    );
  }

  let body: unknown;
  try {
    body = await response.json();
  } catch {
    throw invalidResponseError();
  }
  const parsed = siblingsResponseSchema.safeParse(body);
  if (!parsed.success) throw invalidResponseError();
  return {
    owner: parsed.data.owner,
    siblings: parsed.data.siblings,
    source: { account: args.account },
  };
}

function invalidResponseError(): SiblingsError {
  return new SiblingsError("invalid_response", "The vAPI siblings response was invalid.");
}

```

### Core Architecture Module: `packages/core/src/account/siwx.ts`
```
import { getAddress, type Address, type Hex } from "viem";

import { readBoundedBytes } from "../http-response.js";
import type { X402NetworkConfig } from "../pay/x402-networks.js";

export const SIGN_IN_WITH_X = "sign-in-with-x";

const MAX_CHALLENGE_BYTES = 1_048_576;
const MAX_STRING_LENGTH = 16_384;
const MAX_RESOURCES = 64;

export type SIWxSignatureType = "eip191";

export type SIWxExtensionInfo = Readonly<{
  domain: string;
  uri: string;
  statement?: string;
  version: "1";
  nonce: string;
  issuedAt: string;
  expirationTime?: string;
  notBefore?: string;
  requestId?: string;
  resources?: readonly string[];
}>;

export type SIWxSupportedChain = Readonly<{
  chainId: `eip155:${number}`;
  type: SIWxSignatureType;
  signatureScheme?: "eip191" | "eip1271" | "eip6492";
}>;

export type SIWxChallenge = Readonly<{
  info: SIWxExtensionInfo;
  chain: SIWxSupportedChain;
}>;

export type SIWxPayload = SIWxExtensionInfo &
  Readonly<{
    address: Address;
    chainId: `eip155:${number}`;
    type: SIWxSignatureType;
    signatureScheme?: SIWxSupportedChain["signatureScheme"];
    signature: Hex;
  }>;

export type SIWxSigner = Readonly<{
  address: Address;
  signMessage(args: { message: string }): Promise<Hex>;
}>;

export class SIWxError extends Error {
  constructor(
    public readonly code: "invalid_challenge" | "unsupported_challenge" | "origin_mismatch",
    message: string,
    options?: ErrorOptions,
  ) {
    super(message, options);
    this.name = "SIWxError";
  }
}

/**
 * Reads an EVM Sign-In-With-X extension and binds it to the URL which returned the 402.
 * A missing SIWX extension returns null so normal x402 payment parsing can continue.
 */
export function parseSIWxChallenge(
  paymentRequired: unknown,
  configuredNetworks: X402NetworkConfig,
  responseUrl: string | URL,
  requiredNetwork?: string,
): SIWxChallenge | null {
  if (!isRecord(paymentRequired)) {
    throw invalidChallenge("x402 SIWX challenge must be a JSON object.");
  }
  if (paymentRequired.x402Version !== undefined && paymentRequired.x402Version !== 2) {
    throw new SIWxError(
      "unsupported_challenge",
      `Unsupported x402 version: ${String(paymentRequired.x402Version)}.`,
    );
  }
  if (!isRecord(paymentRequired.extensions)) return null;
  const extension = paymentRequired.extensions[SIGN_IN_WITH_X];
  if (extension === undefined) return null;
  if (!isRecord(extension)) {
    throw invalidChallenge("x402 SIWX extension must be an object.");
  }

  const info = parseInfo(extension.info);
  assertSIWxChallengeBoundToOrigin(info, responseUrl);
  if (!Array.isArray(extension.supportedChains) || extension.supportedChains.length === 0) {
    throw invalidChallenge("x402 SIWX extension has no supportedChains array.");
  }
  if (extension.supportedChains.length > MAX_RESOURCES) {
    throw invalidChallenge("x402 SIWX extension has too many supported chains.");
  }

  const chain = extension.supportedChains
    .map(parseSupportedChain)
    .find((candidate): candidate is SIWxSupportedChain => {
      if (!candidate || (requiredNetwork && candidate.chainId !== requiredNetwork)) return false;
      const configured = configuredNetworks[candidate.chainId];
      return Boolean(configured && configured.enabled !== false);
    });
  if (!chain) {
    const requirement = requiredNetwork
      ? `required network ${requiredNetwork}`
      : "a configured EVM network";
    throw new SIWxError("unsupported_challenge", `No x402 SIWX chain matches ${requirement}.`);
  }
  return { info, chain };
}

/** Reads a PAYMENT-REQUIRED header or bounded JSON response body for a SIWX extension. */
export async function parseSIWxResponse(
  response: Response,
  configuredNetworks: X402NetworkConfig,
  responseUrl: string | URL = response.url,
  requiredNetwork?: string,
): Promise<SIWxChallenge | null> {
  const header = response.headers.get("payment-required");
  let headerError: unknown;
  if (header) {
    try {
      return parseSIWxChallenge(
        decodeBase64Json(header),
        configuredNetworks,
        responseUrl,
        requiredNetwork,
      );
    } catch (error) {
      headerError = error;
    }
  }
  try {
    return parseSIWxChallenge(
      await readBoundedJson(response),
      configuredNetworks,
      responseUrl,
      requiredNetwork,
    );
  } catch (error) {
    if (headerError instanceof SIWxError) throw headerError;
    if (error instanceof SIWxError) throw error;
    throw invalidChallenge(
      "x402 402 response has neither a valid payment-required header nor a JSON SIWX body.",
      error,
    );
  }
}

/** Formats the canonical EIP-4361 message used by the official SIWX extension. */
export function createSIWxMessage(challenge: SIWxChallenge, address: Address): string {
  const { info, chain } = challenge;
  const chainId = parseEip155ChainId(chain.chainId);
  const lines = [
    `${info.domain} wants you to sign in with your Ethereum account:`,
    getAddress(address),
    "",
    info.statement ?? "",
    "",
    `URI: ${info.uri}`,
    `Version: ${info.version}`,
    `Chain ID: ${chainId}`,
    `Nonce: ${info.nonce}`,
    `Issued At: ${info.issuedAt}`,
  ];
  if (info.expirationTime) lines.push(`Expiration Time: ${info.expirationTime}`);
  if (info.notBefore) lines.push(`Not Before: ${info.notBefore}`);
  if (info.requestId) lines.push(`Request ID: ${info.requestId}`);
  if (info.resources?.length) {
    lines.push("Resources:", ...info.resources.map((resource) => `- ${resource}`));
  }
  return lines.join("\n");
}

/** Validates origin binding again immediately before requesting a personal signature. */
export async function buildSIWxProof(args: {
  signer: SIWxSigner;
  challenge: SIWxChallenge;
  responseUrl: string | URL;
}): Promise<{
  payload: SIWxPayload;
  headers: Readonly<{ "SIGN-IN-WITH-X": string }>;
}> {
  assertSIWxChallengeBoundToOrigin(args.challenge.info, args.responseUrl);
  const address = getAddress(args.signer.address);
  const signature = await args.signer.signMessage({
    message: createSIWxMessage(args.challenge, address),
  });
  if (!/^0x[0-9a-fA-F]+$/.test(signature)) {
    throw new Error("SIWX signer returned a non-hex EVM signature.");
  }
  const payload: SIWxPayload = {
    ...args.challenge.info,
    address,
    chainId: args.challenge.chain.chainId,
    type: args.challenge.chain.type,
    ...(args.challenge.chain.signatureScheme
      ? { signatureScheme: args.challenge.chain.signatureScheme }
      : {}),
    signature,
  };
  return {
    payload,
    headers: { "SIGN-IN-WITH-X": encodeBase64Json(payload) },
  };
}

export function assertSIWxChallengeBoundToOrigin(
  info: Pick<SIWxExtensionInfo, "domain" | "uri">,
  responseUrl: string | URL,
): void {
  let resource: URL;
  try {
    resource = typeof responseUrl === "string" ? new URL(responseUrl) : responseUrl;
  } catch (error) {
    throw invalidChallenge("SIWX response URL is invalid.", error);
  }
  if (info.domain !== resource.host) {
    throw new SIWxError(
      "origin_mismatch",
      `SIWX challenge domain ${JSON.stringify(info.domain)} does not match resource host ${JSON.stringify(resource.host)}. Refusing to sign.`,
    );
  }
  let uri: URL;
  try {
    uri = new URL(info.uri);
  } catch (error) {
    throw invalidChallenge(`SIWX challenge uri ${JSON.stringify(info.uri)} is invalid.`, error);
  }
  if (uri.origin !== resource.origin) {
    throw new SIWxError(
      "origin_mismatch",
      `SIWX challenge uri origin ${JSON.stringify(uri.origin)} does not match resource origin ${JSON.stringify(resource.origin)}. Refusing to sign.`,
    );
  }
}

function parseInfo(value: unknown): SIWxExtensionInfo {
  if (!isRecord(value)) throw invalidChallenge("x402 SIWX extension has no info object.");
  const domain = readRequiredString(value, "domain", 255);
  const uri = readRequiredString(value, "uri");
  const version = readRequiredString(value, "version", 16);
  const nonce = readRequiredString(value, "nonce", 256);
  const issuedAt = readRequiredString(value, "issuedAt", 128);
  if (version !== "1") {
    throw new SIWxError("unsupported_challenge", `Unsupported SIWX version: ${version}.`);
  }
  if (!/^[a-zA-Z0-9]{8,}$/.test(nonce)) {
    throw invalidChallenge("x402 SIWX nonce must contain at least 8 alphanumeric characters.");
  }
  assertDateTime(issuedAt, "issuedAt");
  const statement = readOptionalString(value, "statement");
  const expirationTime = readOptionalString(value, "expirationTime", 128);
  const notBefore = readOptionalString(value, "notBefore", 128);
  const requestId = readOptionalString(value, "requestId");
  for (const [field, candidate] of [
    ["uri", uri],
    ["statement", statement],
    ["requestId", requestId],
  ] as const) {
    if (candidate && /[\r\n]/.test(candidate)) {
      throw invalidChallenge(`x402 SIWX info.${field} must not contain line breaks.`);
    }
  }
  if (expirationTime) assertDateTime(expirationTime, "expirationTime");
  if (notBefore) assertDateTime(notBefore, "notBefore");

  let resources: string[] | undefined;
  if (value.resources !== undefined) {
    if (!Array.isArray(value.resources) || value.resources.length > MAX_RESOURCES) {
      throw invalidChallenge("x402 SIWX resources must be a bounded array of URIs.");
    }
    resources = value.resources.map((resource) => {
      if (
        typeof resource !== "string" ||
        resource.length === 0 ||
        resource.length > MAX_STRING_LENGTH
      ) {
        throw invalidChallenge("x402 SIWX resource URI is invalid or too long.");
      }
      try {
        new URL(resource);
        return resource;
      } catch (error) {
        throw invalidChallenge(
          `x402 SIWX resource URI ${JSON.stringify(resource)} is invalid.`,
          error,
        );
      }
    });
  }
  return {
    domain,
    uri,
    version: "1",
    nonce,
    issuedAt,
    ...(statement ? { statement } : {}),
    ...(expirationTime ? { expirationTime } : {}),
    ...(notBefore ? { notBefore 
```

### Core Architecture Module: `packages/core/src/atomic-file.ts`
```
import { randomBytes } from "node:crypto";
import { link, mkdir, open, readdir, readFile, rename, stat, unlink } from "node:fs/promises";
import type { FileHandle } from "node:fs/promises";
import { basename, dirname, join } from "node:path";

import { hasErrorCode, isAlreadyExists, isMissingFile } from "./errno.js";
import { lockOwnerPid } from "./lock-owner.js";

const DEFAULT_LOCK_TIMEOUT_MS = 2_000;
const LOCK_RETRY_MS = 20;
const LOCK_STALE_AFTER_MS = 120_000;
const LOCK_HEARTBEAT_MS = 30_000;

export interface WriteJsonAtomicOptions {
  mode?: number;
}

export interface FileLockOptions {
  timeoutMs?: number;
  lockedMessage?: string;
  /** Stale window shared with older clients that write empty locks and ignore ownership. */
  legacyStaleAfterMs?: number;
}

type LockAttempt = {
  deadline: number;
  options: FileLockOptions;
};

interface AtomicFileTestHooks {
  beforeDirectorySync?: (directory: string) => void | Promise<void>;
  beforeLockRelease?: (path: string) => void | Promise<void>;
  afterLockHandleClose?: (path: string) => void | Promise<void>;
  beforeTombUnlink?: (tombPath: string) => void | Promise<void>;
  beforeLockAttempt?: (path: string) => void | Promise<void>;
  afterLockCreate?: (path: string) => void | Promise<void>;
  beforeStaleLockBreak?: (path: string) => void | Promise<void>;
  afterLockRename?: (tombPath: string) => void | Promise<void>;
  afterMismatchedLockRename?: (path: string) => void | Promise<void>;
  afterMismatchedLockRestore?: (path: string) => void | Promise<void>;
  isProcessAlive?: (pid: number) => boolean;
}

let atomicFileTestHooks: AtomicFileTestHooks | undefined;

export function __setAtomicFileTestHooks(hooks: AtomicFileTestHooks | undefined): void {
  atomicFileTestHooks = hooks;
}

export class FileLockedError extends Error {
  constructor(message = "Timed out waiting for the file lock.") {
    super(message);
    this.name = "FileLockedError";
  }
}

export async function writeJsonAtomic(
  path: string,
  value: unknown,
  options: WriteJsonAtomicOptions = {},
): Promise<void> {
  const directory = dirname(path);
  await mkdir(directory, { recursive: true, mode: 0o700 });
  const temporaryPath = join(
    directory,
    `.${basename(path)}.${process.pid}.${randomBytes(6).toString("hex")}.tmp`,
  );
  let handle: FileHandle | undefined;
  try {
    handle = await open(temporaryPath, "wx", options.mode ?? 0o600);
    await handle.writeFile(`${JSON.stringify(value, null, 2)}\n`, "utf8");
    await handle.sync();
    await handle.close();
    handle = undefined;
    await rename(temporaryPath, path);

    // Windows cannot flush a directory handle; NTFS journals the entry itself.
    if (process.platform !== "win32") {
      const directoryHandle = await open(directory, "r");
      try {
        await atomicFileTestHooks?.beforeDirectorySync?.(directory);
        await directoryHandle.sync();
      } finally {
        await directoryHandle.close();
      }
    }
  } catch (error) {
    await handle?.close().catch(() => undefined);
    await unlink(temporaryPath).catch(() => undefined);
    throw error;
  }
}

export async function withFileLock<T>(
  lockPath: string,
  fn: () => Promise<T>,
  options: FileLockOptions = {},
): Promise<T> {
  await mkdir(dirname(lockPath), { recursive: true, mode: 0o700 });
  const deadline = Date.now() + (options.timeoutMs ?? DEFAULT_LOCK_TIMEOUT_MS);
  const attempt = {
    deadline,
    options: {
      ...options,
      lockedMessage:
        options.lockedMessage ??
        `Timed out waiting for the file lock at ${lockPath}. Remove it and its .stale.* files only when no vAPI command is running.`,
    },
  };
  const { legacyStaleAfterMs } = options;
  const heartbeatMs =
    legacyStaleAfterMs === undefined
      ? LOCK_HEARTBEAT_MS
      : Math.min(LOCK_HEARTBEAT_MS, legacyStaleAfterMs / 3);
  const ownerRecord = {
    pid: process.pid,
    token: randomBytes(16).toString("hex"),
  };
  const owner = JSON.stringify(ownerRecord);
  const releasedOwner = JSON.stringify({ ...ownerRecord, released: true });
  let handle: FileHandle | undefined;

  try {
    while (handle === undefined) {
      await atomicFileTestHooks?.beforeLockAttempt?.(lockPath);
      try {
        const candidate = await open(lockPath, "wx", 0o600);
        let discarding = false;
        try {
          await candidate.writeFile(owner, "utf8");
          await candidate.sync();
          await atomicFileTestHooks?.afterLockCreate?.(lockPath);
          // A legacy takeover can displace an empty candidate before its owner is written.
          const takeover = await lockTakeoverInProgress(lockPath);
          const displaced = (await candidate.stat()).nlink === 0;
          if (takeover || displaced) {
            discarding = true;
            if (!displaced) await removeOwnedLock(lockPath, [owner], attempt);
            await candidate.close();
            await removeAbandonedLockTombs(lockPath, legacyStaleAfterMs);
            if (Date.now() >= deadline) {
              throw new FileLockedError(attempt.options.lockedMessage);
            }
            await new Promise((resolve) => setTimeout(resolve, LOCK_RETRY_MS));
            continue;
          }
          handle = candidate;
        } catch (error) {
          // A failed read can restore our candidate at the original path. Mark only
          // this inode, even if another contender has moved or replaced it.
          await markLockReleased(candidate, releasedOwner).catch(() => undefined);
          await candidate.close().catch(() => undefined);
          if (!discarding) {
            await removeOwnedLock(lockPath, [owner, releasedOwner], attempt).catch(() => undefined);
          }
          throw error;
        }
      } catch (error) {
        if (!isAlreadyExists(error)) throw error;
        await removeStaleLock(lockPath, attempt);
        if (Date.now() >= deadline) {
          throw new FileLockedError(attempt.options.lockedMessage);
        }
        await new Promise((resolve) => setTimeout(resolve, LOCK_RETRY_MS));
      }
    }
  } catch (error) {
    // A failed attempt leaves no tomb with its own record: a live process's
    // unreleased tomb blocks every later caller.
    await removeOwnedTombs(lockPath, [owner, releasedOwner]).catch(() => undefined);
    throw error;
  }

  const ownedHandle = handle;
  const heartbeat = setInterval(() => {
    const time = new Date();
    void ownedHandle.utimes(time, time).catch(() => undefined);
  }, heartbeatMs);
  heartbeat.unref();

  try {
    return await fn();
  } finally {
    clearInterval(heartbeat);
    try {
      try {
        await atomicFileTestHooks?.beforeLockRelease?.(lockPath);
        await markLockReleased(ownedHandle, releasedOwner);
      } finally {
        try {
          await ownedHandle.close();
          await atomicFileTestHooks?.afterLockHandleClose?.(lockPath);
        } finally {
          await removeOwnedLock(lockPath, [owner, releasedOwner], {
            ...attempt,
            deadline: Date.now() + (options.timeoutMs ?? DEFAULT_LOCK_TIMEOUT_MS),
          });
        }
      }
    } catch {
      // Release failures cannot undo the finished operation; an unremoved lock
      // is reported as busy by the next caller.
    }
  }
}

async function removeStaleLock(path: string, attempt: LockAttempt): Promise<void> {
  try {
    const owner = await readFile(path, "utf8");
    if (lockOwnerReleased(owner)) {
      await removeOwnedLock(path, [owner], attempt);
      return;
    }
    if (
      !lockOwnerAbandoned(owner, (await stat(path)).mtimeMs, attempt.options.legacyStaleAfterMs)
    ) {
      return;
    }
    await atomicFileTestHooks?.beforeStaleLockBreak?.(path);
    await removeOwnedLock(path, [owner], attempt, true);
  } catch (error) {
    if (!isMissingFile(error)) throw error;
  }
}

async function removeOwnedLock(
  path: string,
  owners: readonly string[],
  attempt: LockAttempt,
  staleDeadOwner = false,
): Promise<void> {
  const tombPath = `${path}.stale.${randomBytes(16).toString("hex")}`;
  try {
    await rename(path, tombPath);
  } catch (error) {
    if (isMissingFile(error)) {
      // A stale observation does not authorize deleting another waiter's tomb.
      if (!staleDeadOwner) await removeOwnedTombs(path, owners);
      const currentOwner = await readFile(path, "utf8").catch(() => undefined);
      if (currentOwner !== undefined && owners.includes(currentOwner)) {
        if (Date.now() >= attempt.deadline)
          throw new FileLockedError(attempt.options.lockedMessage);
        await removeOwnedLock(path, owners, attempt, staleDeadOwner);
      }
      return;
    }
    throw error;
  }

  let pendingError: unknown;
  let renamedOwner: string | undefined;
  let mismatched = false;
  let restore = false;
  try {
    await atomicFileTestHooks?.afterLockRename?.(tombPath);
    renamedOwner = await readFile(tombPath, "utf8");
    if (!lockOwnerReleased(renamedOwner)) {
      if (!owners.includes(renamedOwner)) {
        mismatched = true;
        await atomicFileTestHooks?.afterMismatchedLockRename?.(path);
        restore = !lockOwnerReleased(await readFile(tombPath, "utf8"));
      } else if (staleDeadOwner) {
        // A holder in another PID namespace may have refreshed the inode since the first read.
        restore = !lockOwnerAbandoned(
          renamedOwner,
          (await stat(tombPath)).mtimeMs,
          attempt.options.legacyStaleAfterMs,
        );
      }
    }
  } catch (error) {
    if (isMissingFile(error)) return;
    pendingError = error;
    restore = true;
  }

  // Keep the tomb as a barrier to new holders until the original inode is back at path.
  if (restore) await restoreRenamedLock(path, tombPath, attempt);
  if (mismatched && pendingError === undefined) {
    await atomicFileTestHooks?.afterMismatchedLockRestore?.(path);
  }
  try {
    await atomicFileTestHooks?.beforeTombUnlink?.(tombPath);
    await unlink(tombPath);
  } catch (error) {
  
```

### Core Architecture Module: `packages/core/src/audit.ts`
```
import { appendFile, chmod, mkdir, readFile } from "node:fs/promises";
import { join } from "node:path";

import type { RunRef } from "./pay/run-ref.js";
import { isMissingFile } from "./config.js";

/**
 * The local trail of everything that touched a key or a wallet: one JSON line
 * per event in `<home>/audit.log`, mode 0600. It exists so a person can answer
 * "did anything export my phrase while the agent was running" without trusting
 * the agent's own account of it.
 *
 * A line never contains a secret. It records what happened, to which wallet,
 * its linked owner, whether a terminal was attached, and which agent marker
 * was set — nothing that could help someone spend the wallet.
 */
export const AUDIT_EVENTS = [
  "secret.export.phrase",
  "secret.export.key",
  "wallet.create",
  "wallet.import",
  "wallet.remove",
  "wallet.restore",
  "wallet.rename",
  "wallet.default",
  "wallet.caps",
  "ceiling.swept",
  "ceiling.sweep_failed",
  // A 0.5 keystore moved into the device vault. The line carries the wallet
  // name and address only, never the old passphrase or private key.
  "vault.migrate",
  // Vault lifecycle only. These lines never carry a password or phrase.
  "vault.protect",
  "vault.unprotect",
  "vault.backup_shown",
  "vault.restore",
  // A wallet's passphrase entering or leaving the OS secret store. The
  // passphrase itself is never here; only that an agent can now use it.
  "wallet.unlock",
  "wallet.lock",
  // An MCP session switching its active wallet. Nothing on disk changes, but
  // the wallet the agent pays from does, so the line has to be there.
  "wallet.use.session",
  "passphrase.change",
  // The registry API key a provider publishes with entering or leaving this
  // machine. The key itself is never in the line; only that one is now here.
  "auth.key.set",
  "auth.key.clear",
  "agent.linked",
  "agent.unlinked",
  // Agent run lifecycle only. These lines must never contain secrets.
  "agent.run.start",
  "agent.run.step",
  "agent.run.pay",
  "agent.run.declined",
  "agent.run.end",
  // One swarm member's own key sent to a remote sandbox. The line names the
  // account and the runtime/sandbox only, never the key or a credential.
  "agent.remote_key_exported",
  // A remote key export refused before any key was read. The line names the
  // account and the reason only.
  "agent.remote_key_refused",
  // Router balance purchases and automatic refills. These lines record only
  // the tier/network or a safe refusal class, never an access token or key.
  "router.buy",
  "router.refill.declined",
  // A listing this machine created or moved through the registry's states.
  // The slug is not a secret, so it is worth having in the trail.
  "listing.publish",
  "listing.status",
  // The wallet proving it is the payee of indexed listings, to own them.
  "listing.claim",
] as const;

export type AuditEvent = (typeof AUDIT_EVENTS)[number];

export type AuditRecord = {
  event: AuditEvent;
  /** The agent run responsible for this event, when it happened inside a run. */
  run?: RunRef;
  /** The wallet the event acted on, when one was selected. */
  wallet?: string;
  /** The owner wallet of a linked agent. Never an access token or Router key. */
  owner?: string;
  /** Whether a real terminal was attached when the event happened. */
  tty: boolean;
  /** The agent or CI variable that was set, if any. */
  agentMarker?: string;
  /** A short human note, such as a refusal or a new name. Never a secret. */
  detail?: string;
};

export type AuditEntry = AuditRecord & { time: string };

export const AUDIT_FILE = "audit.log";

export type AuditOptions = {
  /** Injected clock, so tests get a fixed timestamp. */
  now?: () => Date;
};

export function auditLogPath(home: string): string {
  return join(home, AUDIT_FILE);
}

/**
 * Appends one line. Append-only from the client's point of view: nothing in
 * vAPI ever rewrites or truncates this file, and a failure to write it must
 * never be swallowed by the caller, since a missing line is the interesting
 * case.
 */
export async function appendAudit(
  home: string,
  record: AuditRecord,
  options: AuditOptions = {},
): Promise<AuditEntry> {
  const entry: AuditEntry = {
    time: (options.now?.() ?? new Date()).toISOString(),
    event: record.event,
    ...(record.run === undefined ? {} : { run: record.run }),
    ...(record.wallet === undefined ? {} : { wallet: record.wallet }),
    ...(record.owner === undefined ? {} : { owner: record.owner }),
    tty: record.tty,
    ...(record.agentMarker === undefined ? {} : { agentMarker: record.agentMarker }),
    ...(record.detail === undefined ? {} : { detail: record.detail }),
  };
  const path = auditLogPath(home);
  await mkdir(home, { recursive: true, mode: 0o700 });
  await appendFile(path, `${JSON.stringify(entry)}\n`, { encoding: "utf8", mode: 0o600 });
  // A file that already existed keeps its own mode, so tighten it every time.
  await chmod(path, 0o600);
  return entry;
}

/** The lines written so far, oldest first. An absent log reads as empty. */
export async function readAuditLog(home: string): Promise<AuditEntry[]> {
  let raw: string;
  try {
    raw = await readFile(auditLogPath(home), "utf8");
  } catch (error) {
    if (isMissingFile(error)) return [];
    throw error;
  }
  return raw
    .split("\n")
    .filter((line) => line.trim().length > 0)
    .map((line) => JSON.parse(line) as AuditEntry);
}

```

### Core Architecture Module: `packages/core/src/call/call-contracts-wire.ts`
```
// Extracted from @vapi/call-contracts; schema meaning intentionally unchanged.
//
// Every schema here describes a registry RESPONSE, so all of them are loose
// objects: additive server fields must never fail an installed client, and
// loose parsing passes them through to `--json` consumers unchanged.
import { z } from "zod";

import { listingDisclosureShape } from "./marketplace-contracts.js";
import { isSolanaAddress } from "../wallet/svm.js";
import { SOLANA_MAINNET_CAIP2 } from "../pay/x402-networks.js";

export const CALLABLE_KIND = "agent" as const;
export const CALLABLE_CATEGORIES = ["ai", "data", "crypto", "compute", "search"] as const;

export const callableCategorySchema = z.enum(CALLABLE_CATEGORIES);
export type CallableCategory = z.infer<typeof callableCategorySchema>;

// Public discovery also federates API records whose provider catalog does not
// publish vAPI's internal category taxonomy. `other` belongs to the wire seam
// only; it is deliberately excluded from callable listing and publish policy.
export const DISCOVERY_CATEGORIES = [...CALLABLE_CATEGORIES, "other"] as const;
// Category and tier are labels used for display and filtering. Preserve future
// non-empty values so vocabulary growth cannot hide an executable service.
export const discoveryCategorySchema = z.string().trim().min(1);
export type DiscoveryCategory = z.infer<typeof discoveryCategorySchema>;

export const CALLABLE_CATEGORY_LABELS = {
  ai: { catalog: "AI / LLM", publish: "AI and models" },
  data: { catalog: "Data", publish: "Data" },
  crypto: { catalog: "Crypto", publish: "Crypto" },
  compute: { catalog: "Compute", publish: "Compute" },
  search: { catalog: "Search", publish: "Search" },
} as const satisfies Record<CallableCategory, { catalog: string; publish: string }>;

const CALLABLE_CATEGORY_SET = new Set<string>(CALLABLE_CATEGORIES);

export function isCallableListing(kind: string, category: string): boolean {
  return kind === CALLABLE_KIND && CALLABLE_CATEGORY_SET.has(category);
}

export const serviceTierSchema = z.string().trim().min(1);
export type ServiceTier = z.infer<typeof serviceTierSchema>;

export const discoveryEndpointSchema = z.looseObject({
  name: z.string(),
  method: z.string(),
  url: z.url(),
  price: z.string(),
  description: z.string(),
  operationId: z.string().trim().min(1).optional(),
  requestContentType: z.string().trim().min(1).optional(),
  requestSchema: z.json().optional(),
  responseSchema: z.json().optional().catch(undefined),
  exampleRequest: z
    .looseObject({
      query: z.record(z.string(), z.string()).optional().catch(undefined),
      body: z.json().optional(),
    })
    .optional()
    .catch(undefined),
  responseContentType: z.string().trim().min(1).optional(),
  pathTemplate: z.string().trim().min(1).optional(),
  pathParameters: z.array(z.string().trim().min(1)).optional(),
  payment: z
    .union([
      z.looseObject({
        scheme: z.literal("exact"),
        network: z.string().regex(/^eip155:\d+$/),
        asset: z.string().regex(/^0x[0-9a-fA-F]{40}$/),
        payTo: z.string().regex(/^0x[0-9a-fA-F]{40}$/),
        checkedAt: z.iso.datetime(),
      }),
      z.looseObject({
        scheme: z.literal("exact"),
        network: z.union([
          z.string().regex(/^solana:[-_a-zA-Z0-9]{1,32}$/),
          z.literal(SOLANA_MAINNET_CAIP2),
        ]),
        asset: z.string().refine(isSolanaAddress, "Expected a Solana base58 address."),
        payTo: z.string().refine(isSolanaAddress, "Expected a Solana base58 address."),
        checkedAt: z.iso.datetime(),
      }),
      z.looseObject({
        protocol: z.literal("mpp"),
        intent: z.enum(["charge", "authorize", "subscription"]).nullable(),
        method: z.string().trim().min(1).max(40).nullable(),
        checkedAt: z.iso.datetime(),
        // Keep common x402 properties readable on the union while making it
        // impossible for MPP metadata to masquerade as executable x402 terms.
        network: z.never().optional(),
        payTo: z.never().optional(),
      }),
      z.looseObject({
        // Future payment protocols remain visible to callers so the payment
        // layer can refuse them explicitly instead of discovery losing the row.
        protocol: z.string().trim().min(1).max(40),
        checkedAt: z.iso.datetime(),
        network: z.never().optional(),
        payTo: z.never().optional(),
      }),
    ])
    .optional(),
});
export type DiscoveryEndpoint = z.infer<typeof discoveryEndpointSchema>;

export const serviceSummarySchema = z.looseObject({
  id: z.string(),
  name: z.string(),
  description: z.string(),
  category: discoveryCategorySchema,
  tier: serviceTierSchema,
  ...listingDisclosureShape,
  verified: z.boolean(),
  wrapped: z.boolean(),
  price: z.string(),
  networks: z.array(z.string()),
  endpoints: z.array(discoveryEndpointSchema),
});
export type ServiceSummary = z.infer<typeof serviceSummarySchema>;

// The public route is both the browse/list and query/search surface. The wire
// envelope is intentionally identical in both modes.
export const searchServicesResponseSchema = z.looseObject({
  services: z.array(serviceSummarySchema),
});
export type SearchServicesResponse = z.infer<typeof searchServicesResponseSchema>;

export const listServicesResponseSchema = searchServicesResponseSchema;
export type ListServicesResponse = z.infer<typeof listServicesResponseSchema>;

// Existing names retained for the Calls service and Agent Cash consumers.
export const discoveryServiceSchema = serviceSummarySchema;
export type DiscoveryService = ServiceSummary;
export const discoveryResponseSchema = searchServicesResponseSchema;
export type DiscoverServicesResult = SearchServicesResponse;

```

### Core Architecture Module: `packages/core/src/call/call-contracts.ts`
```
// Extracted from @vapi/call-contracts; catalog behavior intentionally unchanged.
import {
  discoveryResponseSchema,
  type DiscoveryEndpoint,
  type DiscoveryService,
} from "./call-contracts-wire.js";

export type CallTarget = DiscoveryEndpoint;

export type DiscoveryCatalogErrorCode =
  | "no_endpoint"
  | "ambiguous_default"
  | "malformed_url"
  | "blank_method"
  | "invalid_endpoint_name"
  | "duplicate_endpoint_name"
  | "service_not_found"
  | "endpoint_not_found"
  | "invalid_discovery";

export class DiscoveryCatalogError extends Error {
  readonly name = "DiscoveryCatalogError";
  readonly code: DiscoveryCatalogErrorCode;
  readonly serviceId: string | undefined;

  constructor(
    code: DiscoveryCatalogErrorCode,
    message: string,
    serviceId?: string,
    /** Present when every candidate endpoint declares a payment network. */
    public readonly paymentNetworks?: readonly string[],
  ) {
    super(message);
    this.code = code;
    this.serviceId = serviceId;
  }
}

/** Bundled interface packages can carry separate copies of the error class. */
export function isDiscoveryCatalogError(error: unknown): error is DiscoveryCatalogError {
  if (
    !(error instanceof Error) ||
    error.name !== "DiscoveryCatalogError" ||
    !("code" in error) ||
    typeof error.code !== "string"
  ) {
    return false;
  }
  const networks = Reflect.get(error, "paymentNetworks") as unknown;
  return (
    networks === undefined ||
    (Array.isArray(networks) && networks.every((network) => typeof network === "string"))
  );
}

/**
 * A resolved endpoint plus the service record that carried it. Listing-level
 * disclosures such as `group` and `fee` live on the service, not the endpoint,
 * so anything that has to show them needs both halves.
 */
export type ResolvedListing = {
  service: DiscoveryService;
  endpoint: CallTarget;
};

export type DiscoveryCatalog = {
  services: DiscoveryService[];
  resolve(serviceId: string, endpointName?: string): CallTarget;
  resolveListing(serviceId: string, endpointName?: string): ResolvedListing;
};

export function parseDiscovery(raw: unknown): DiscoveryCatalog {
  const parsed = discoveryResponseSchema.safeParse(raw);
  if (!parsed.success) {
    const malformedUrl = parsed.error.issues.find(
      (issue) => issue.path.at(-1) === "url" && issue.path.includes("endpoints"),
    );
    if (malformedUrl) {
      const serviceIndex = pathIndexAfter(malformedUrl.path, "services");
      const serviceId = rawServiceId(raw, serviceIndex);
      throw new DiscoveryCatalogError(
        "malformed_url",
        `Service ${JSON.stringify(serviceId ?? "unknown")} has a malformed endpoint URL.`,
        serviceId,
      );
    }
    throw new DiscoveryCatalogError("invalid_discovery", "Discovery response is malformed.");
  }
  for (const service of parsed.data.services) {
    buildTargets(service);
  }

  const resolveListing = (serviceId: string, endpointName?: string): ResolvedListing => {
    const service = parsed.data.services.find((candidate) => candidate.id === serviceId);
    if (!service) {
      throw new DiscoveryCatalogError(
        "service_not_found",
        `No payable endpoint found for service ${JSON.stringify(serviceId)}.`,
        serviceId,
      );
    }
    return { service, endpoint: resolveTarget(service, endpointName) };
  };

  return {
    services: parsed.data.services,
    resolve: (serviceId, endpointName) => resolveListing(serviceId, endpointName).endpoint,
    resolveListing,
  };
}

function resolveTarget(service: DiscoveryService, endpointName?: string): CallTarget {
  const { targets, targetsByName } = buildTargets(service);
  if (endpointName !== undefined) {
    const selected = targetsByName.get(endpointName.trim());
    if (!selected) {
      throw new DiscoveryCatalogError(
        "endpoint_not_found",
        `Service ${JSON.stringify(service.id)} has no endpoint ${JSON.stringify(endpointName)}. Available endpoints: ${[...targetsByName.keys()].join(", ")}.`,
        service.id,
      );
    }
    return { ...selected };
  }

  if (targets.size !== 1) {
    const paymentNetworks = service.endpoints.flatMap((endpoint) =>
      typeof endpoint.payment?.network === "string" ? [endpoint.payment.network] : [],
    );
    throw new DiscoveryCatalogError(
      "ambiguous_default",
      `Service ${JSON.stringify(service.id)} has ${targets.size} distinct payable endpoints. Choose one with endpoint: ${[...targetsByName.keys()].join(", ")}.`,
      service.id,
      paymentNetworks.length === service.endpoints.length ? paymentNetworks : undefined,
    );
  }

  return targets.values().next().value!;
}

function buildTargets(service: DiscoveryService): {
  targets: Map<string, CallTarget>;
  targetsByName: Map<string, CallTarget>;
} {
  if (service.endpoints.length === 0) {
    throw new DiscoveryCatalogError(
      "no_endpoint",
      `Service ${JSON.stringify(service.id)} has no payable endpoint.`,
      service.id,
    );
  }

  const namedEndpoints = [...service.endpoints].sort((left, right) =>
    compareNames(left.name.trim(), right.name.trim()),
  );
  const names = new Set<string>();
  const targets = new Map<string, CallTarget>();
  const targetsByName = new Map<string, CallTarget>();

  for (const endpoint of namedEndpoints) {
    const name = endpoint.name.trim();
    if (!name) {
      throw new DiscoveryCatalogError(
        "invalid_endpoint_name",
        `Service ${JSON.stringify(service.id)} has a blank endpoint name.`,
        service.id,
      );
    }
    if (names.has(name)) {
      throw new DiscoveryCatalogError(
        "duplicate_endpoint_name",
        `Service ${JSON.stringify(service.id)} has duplicate endpoint name ${JSON.stringify(name)}.`,
        service.id,
      );
    }
    names.add(name);

    const method = endpoint.method.trim().toUpperCase();
    if (!method) {
      throw new DiscoveryCatalogError(
        "blank_method",
        `Service ${JSON.stringify(service.id)} has a blank endpoint method.`,
        service.id,
      );
    }

    const url = new URL(endpoint.url);
    if (url.protocol !== "http:" && url.protocol !== "https:") {
      throw new DiscoveryCatalogError(
        "malformed_url",
        `Service ${JSON.stringify(service.id)} has a non-HTTP endpoint URL.`,
        service.id,
      );
    }
    const transportKey = `${method}\u0000${endpoint.url}`;
    const normalized = { ...endpoint, name, method };
    targetsByName.set(name, normalized);
    if (!targets.has(transportKey)) targets.set(transportKey, normalized);
  }

  return { targets, targetsByName };
}

function compareNames(left: string, right: string): number {
  return left < right ? -1 : left > right ? 1 : 0;
}

function pathIndexAfter(path: PropertyKey[], key: PropertyKey): number | undefined {
  const keyIndex = path.indexOf(key);
  const candidate = path[keyIndex + 1];
  return typeof candidate === "number" ? candidate : undefined;
}

function rawServiceId(raw: unknown, serviceIndex: number | undefined): string | undefined {
  if (serviceIndex === undefined || typeof raw !== "object" || raw === null) {
    return undefined;
  }
  const services = Reflect.get(raw, "services");
  if (!Array.isArray(services)) {
    return undefined;
  }
  const service = services[serviceIndex];
  if (typeof service !== "object" || service === null) {
    return undefined;
  }
  const id = Reflect.get(service, "id");
  return typeof id === "string" ? id : undefined;
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #153** (2026-12-08): **Router chat returns empty content with usage tokens on CLI 0.17.5. Exit code is 0, but no model response is displayed. This also happened on CLI 0.17.3.**
  *Symptoms*: ### Before you file  - [x] I am on the latest release (`npm view vapi-network version`) or I say below why I cannot update - [x] I searched open and closed issues for this message  ### Version  0.17.5  ### Surface  CLI  ### Operating system  Windows  ### Steps to reproduce  1. Install or update vapi-network CLI to version 0.17.5:    npm i -g vapi-network@latest  2. Verify CLI version:    vapi --version  3. Verify agent status:    vapi whoami --account main  4. Check Router usage:    vapi router usage --account main  5. Run Router Chat:    vapi router chat --account main --model venice/deepseek-v3.2 --max-tokens 100 "Explain how decentralized AI networks can improve access to artificial intelligence. Give three practical benefits."  6. Check PowerShell exit code:    $LASTEXITCODE  7. Run the same request with JSON output:    vapi router chat --account main --model venice/deepseek-v3.2 --max-tokens 50 "Say hello." --json  [2026-12-04T10-40-50-501Z.json](https://github.com/user-attachments/files/35865371/2026-12-04T10-40-50-501Z.json)  ### Expected and actual result  Expected: Router Chat should return a readable response from the selected AI model.  Actual: The command exits with code 0 but displays no model response.  When using --json, the CLI returns: {"model":"venice/deepseek-v3.2","content":"","usage":{"prompt_tokens":7,"completion_tokens":50,"total_tokens":57}}  The content field is empty even though token usage is reported.  The issue occurred on CLI versions 0.17.3 and 

- **Issue #109** (2026-12-01): **vapi pay crashes with "Cannot convert argument to a ByteString" (char 8230) calling stablecoingateways**
  *Symptoms*: ### Before you file  - [x] I am on the latest release (`npm view vapi-network version`) or I say below why I cannot update - [x] I searched open and closed issues for this message  ### Version  0.16.0  ### Surface  CLI  ### Operating system  macOS  ### Steps to reproduce  vapi pay "https://api.stablecoingateways.com/v1/fx/rates?base=EUR&symbols=USD,GBP" --method GET --max 0.002  ### Expected and actual result  Expected: the call completes or fails with a readable error. Actual: the CLI crashes with the ByteString error and prints no receipt ID. vapi receipts shows status error and no transaction.  ### Environment  Node.js: v24.15.0 OS: macOS on an Intel iMac (Terminal, zsh) vapi client: 0.16.0, installed globally with npm Agent client: none (ran `vapi pay` directly in Terminal) Secrets: macOS Keychain (vault status: unlocked on this device) Proxy: none (no proxy environment variables set)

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

### Incident Patch 1: `101401ec` (2026-12-23)
**Commit Message**: fix(core): preserve unverified file locks and bound recovery (#290)

Signed-off-by: vAPI Development <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -22,6 +22,7 @@ sentence under it is the summary shown on the
 
 ### Fixed
 
+- A command waiting for a file lock now keeps the lock in place if it cannot verify who holds it. Recovery stops at the wait deadline.
 - Automatic ceiling sweeps skip accounts whose sweep destination is their own wallet.
 - `--help` and `-h` show usage for every CLI command and verb without running it. A standalone `-h` now opens help even where a command accepts free text. `vapi claude --help` and `vapi codex --help` show the launcher's usage; a help flag after the tool's own arguments is still forwarded to the tool.
 - `vapi report --send`, `vapi task fund` and local `tasks.fund` honor `allowPrivateNetwork` when uploading a report or funding Tasks escrow with x402. Previously, a proxy DNS answer could block those requests even with the setting enabled.
```

**File**: `packages/core/src/atomic-file.test.ts` (modified, +308/-26)
```diff
@@ -1,11 +1,12 @@
+import * as fs from "node:fs/promises";
 import {
-  mkdir,
   mkdtemp,
   readdir,
   readFile,
   rename,
   rm,
   stat,
+  unlink,
   utimes,
   writeFile,
 } from "node:fs/promises";
@@ -21,6 +22,43 @@ import {
   writeJsonAtomic,
 } from "./atomic-file.js";
 
+import { holdInChild } from "./child-process.fixture.js";
+
+vi.mock("node:fs/promises", { spy: true });
+const realReadFile = (await vi.importActual<typeof fs>("node:fs/promises")).readFile;
+
+function pausePoint() {
+  let entered!: () => void;
+  let resume!: () => void;
+  const reached = new Promise<void>((resolve) => (entered = resolve));
+  const released = new Promise<void>((resolve) => (resume = resolve));
+  return {
+    reached,
+    resume,
+    async pause() {
+      entered();
+      await released;
+    },
+  };
+}
+
+function startHolder(directory: string) {
+  return holdInChild(
+    directory,
+    import.meta.dirname,
+    `
+    import { once } from "node:events";
+    import { withFileLock, writeJsonAtomic } from "./atomic-file.ts";
+    await withFileLock("state.lock", async () => {
+      const done = once(process, "disconnect");
+      process.send("locked");
+      await done;
+      await writeJsonAtomic("state.json", { writer: "holder" });
+    }, { legacyStaleAfterMs: 30000 });
+  `,
+  );
+}
+
 const temporaryDirectories: string[] = [];
 
 afterEach(async () => {
@@ -94,6 +132,79 @@ describe("writeJsonAtomic", () => {
 });
 
 describe("withFileLock", () => {
+  it.each(["discard", "acquisition error"])(
+    "keeps a failed candidate reapable after repeated tomb read errors during %s",
+    async (mode) => {
+      const directory = await temporaryDirectory();
+      const path = join(directory, "state.lock");
+      const failure = Object.assign(new Error("too many open files"), { code: "EMFILE" });
+      if (mode === "discard") {
+        await writeFile(path + ".stale.old", JSON.stringify({ released: true }));
+      } else {
+        __setAtomicFileTestHooks({
+          afterLockCreate: () => {
+            throw failure;
+          },
+        });
+      }
+      const read = vi.spyOn(fs, "readFile").mockImplementation(async (file, options) => {
+        if (String(file).includes(".stale.")) throw failure;
+        return await realReadFile(file, options);
+      });
+      try {
+        await expect(withFileLock(path, async () => "unexpected")).rejects.toBe(failure);
+      } finally {
+        read.mockRestore();
+        __setAtomicFileTestHooks(undefined);
+      }
+      await expect(withFileLock(path, async () => "next", { timeoutMs: 500 })).resolves.toBe(
+        "next",
+      );
+      expect(await readdir(directory)).toEqual([]);
+    },
+  );
+
+  it("does not rename the replacement of an unlinked candidate", async () => {
+    const directory = await temporaryDirectory();
+    const path = join(directory, "state.lock");
+    const replacement = JSON.stringify({ pid: process.pid, token: "replacement" });
+    const afterLockRename = vi.fn();
+    __setAtomicFileTestHooks({
+      afterLockCreate: async () => {
+        await unlink(path);
+        await writeFile(path, replacement);
+      },
+      afterLockRename,
+    });
+    await expect(
+      withFileLock(path, async () => "unexpected", { timeoutMs: 0 }),
+    ).rejects.toBeInstanceOf(FileLockedError);
+    expect(afterLockRename).not.toHaveBeenCalled();
+    expect(await readFile(path, "utf8")).toBe(replacement);
+  });
+
+  it("refreshes a 30 second lock after 10 seconds", async () => {
+    const directory = await temporaryDirectory();
+    const path = join(directory, "state.lock");
+    vi.useFakeTimers({ toFake: ["setInterval", "clearInterval"] });
+    try {
+      await withFileLock(
+        path,
+        async () => {
+          const past = new Date(Date.now() - 29_000);
+          await utimes(path, past, past);
+          await vi.advanceTimersByTimeAsync(10_000);
+          await expect
+            .poll(async () => (await stat(path)).mtimeMs)
+            .toBeGreaterThan(past.getTime() + 20_000);
+        },
+        { legacyStaleAfterMs: 30_000 },
+      );
+    } finally {
+      vi.useRealTimers();
+    }
+  });
+
   it("retries a candidate discard when its mismatched tomb disappears before the second read", async () => {
     const directory = await temporaryDirectory();
     const lockPath = join(directory, "state.lock");
@@ -152,40 +263,211 @@ describe("withFileLock", () => {
     expect(await readdir(directory)).toEqual([]);
   });
 
-  it("still rejects a candidate tomb read error other than ENOENT after attempting its unlink", async () => {
+  it("restores an unreadable live lock and lets its holder finish writing", async () => {
     const directory = await temporaryDirectory();
     const lockPath = join(directory, "state.lock");
-    const ownTomb = `${lockPath}.stale.own`;
-    const otherOwner = JSON.stringify({ pid: process.pid, token: "other" });
-    let unreadableTomb: string | unde
```

**File**: `packages/core/src/atomic-file.ts` (modified, +101/-36)
```diff
@@ -18,8 +18,15 @@ export interface WriteJsonAtomicOptions {
 export interface FileLockOptions {
   timeoutMs?: number;
   lockedMessage?: string;
+  /** Stale window shared with older clients that write empty locks and ignore ownership. */
+  legacyStaleAfterMs?: number;
 }
 
+type LockAttempt = {
+  deadline: number;
+  options: FileLockOptions;
+};
+
 interface AtomicFileTestHooks {
   beforeDirectorySync?: (directory: string) => void | Promise<void>;
   beforeLockRelease?: (path: string) => void | Promise<void>;
@@ -91,6 +98,20 @@ export async function withFileLock<T>(
 ): Promise<T> {
   await mkdir(dirname(lockPath), { recursive: true, mode: 0o700 });
   const deadline = Date.now() + (options.timeoutMs ?? DEFAULT_LOCK_TIMEOUT_MS);
+  const attempt = {
+    deadline,
+    options: {
+      ...options,
+      lockedMessage:
+        options.lockedMessage ??
+        `Timed out waiting for the file lock at ${lockPath}. Remove it and its .stale.* files only when no vAPI command is running.`,
+    },
+  };
+  const { legacyStaleAfterMs } = options;
+  const heartbeatMs =
+    legacyStaleAfterMs === undefined
+      ? LOCK_HEARTBEAT_MS
+      : Math.min(LOCK_HEARTBEAT_MS, legacyStaleAfterMs / 3);
   const ownerRecord = {
     pid: process.pid,
     token: randomBytes(16).toString("hex"),
@@ -104,47 +125,57 @@ export async function withFileLock<T>(
       await atomicFileTestHooks?.beforeLockAttempt?.(lockPath);
       try {
         const candidate = await open(lockPath, "wx", 0o600);
+        let discarding = false;
         try {
           await candidate.writeFile(owner, "utf8");
           await candidate.sync();
           await atomicFileTestHooks?.afterLockCreate?.(lockPath);
-          if (await lockTakeoverInProgress(lockPath)) {
+          // A legacy takeover can displace an empty candidate before its owner is written.
+          const takeover = await lockTakeoverInProgress(lockPath);
+          const displaced = (await candidate.stat()).nlink === 0;
+          if (takeover || displaced) {
+            discarding = true;
+            if (!displaced) await removeOwnedLock(lockPath, [owner], attempt);
             await candidate.close();
-            await removeOwnedLock(lockPath, [owner]);
-            await removeAbandonedLockTombs(lockPath);
+            await removeAbandonedLockTombs(lockPath, legacyStaleAfterMs);
             if (Date.now() >= deadline) {
-              throw new FileLockedError(options.lockedMessage);
+              throw new FileLockedError(attempt.options.lockedMessage);
             }
             await new Promise((resolve) => setTimeout(resolve, LOCK_RETRY_MS));
             continue;
           }
           handle = candidate;
         } catch (error) {
+          // A failed read can restore our candidate at the original path. Mark only
+          // this inode, even if another contender has moved or replaced it.
+          await markLockReleased(candidate, releasedOwner).catch(() => undefined);
           await candidate.close().catch(() => undefined);
-          await removeOwnedLock(lockPath, [owner]).catch(() => undefined);
+          if (!discarding) {
+            await removeOwnedLock(lockPath, [owner, releasedOwner], attempt).catch(() => undefined);
+          }
           throw error;
         }
       } catch (error) {
         if (!isAlreadyExists(error)) throw error;
-        await removeStaleLock(lockPath);
+        await removeStaleLock(lockPath, attempt);
         if (Date.now() >= deadline) {
-          throw new FileLockedError(options.lockedMessage);
+          throw new FileLockedError(attempt.options.lockedMessage);
         }
         await new Promise((resolve) => setTimeout(resolve, LOCK_RETRY_MS));
       }
     }
   } catch (error) {
     // A failed attempt leaves no tomb with its own record: a live process's
     // unreleased tomb blocks every later caller.
-    await removeOwnedTombs(lockPath, [owner]).catch(() => undefined);
+    await removeOwnedTombs(lockPath, [owner, releasedOwner]).catch(() => undefined);
     throw error;
   }
 
   const ownedHandle = handle;
   const heartbeat = setInterval(() => {
     const time = new Date();
     void ownedHandle.utimes(time, time).catch(() => undefined);
-  }, LOCK_HEARTBEAT_MS);
+  }, heartbeatMs);
   heartbeat.unref();
 
   try {
@@ -160,7 +191,10 @@ export async function withFileLock<T>(
           await ownedHandle.close();
           await atomicFileTestHooks?.afterLockHandleClose?.(lockPath);
         } finally {
-          await removeOwnedLock(lockPath, [owner, releasedOwner]);
+          await removeOwnedLock(lockPath, [owner, releasedOwner], {
+            ...attempt,
+            deadline: Date.now() + (options.timeoutMs ?? DEFAULT_LOCK_TIMEOUT_MS),
+          });
         }
       }
     } catch {
@@ -170,19 +204,20 @@ export async function withFileLock<T>(
   }
 }
 
-async function removeStaleLock(path: string): Promise<void> {
+async function removeStaleLock(path: string, attemp
```

**File**: `packages/core/src/child-process.fixture.ts` (added, +41/-0)
```diff
@@ -0,0 +1,41 @@
+import { fork } from "node:child_process";
+import { once } from "node:events";
+import { join } from "node:path";
+import { build } from "esbuild";
+
+// Run the actual source in a separate Node process, including before the first build.
+export async function holdInChild(directory: string, resolveDir: string, contents: string) {
+  const outfile = join(directory, "holder.mjs");
+  await build({
+    stdin: { contents, resolveDir },
+    bundle: true,
+    platform: "node",
+    format: "esm",
+    outfile,
+  });
+  const child = fork(outfile, [], {
+    cwd: directory,
+    execArgv: [],
+    env: { HOME: directory, VAPI_HOME: directory },
+  });
+  const exited = once(child, "exit");
+  try {
+    await Promise.race([
+      once(child, "message"),
+      exited.then(() => {
+        throw new Error("Child exited before acquiring the lock");
+      }),
+    ]);
+  } catch (error) {
+    child.kill();
+    throw error;
+  }
+  return {
+    child,
+    async release() {
+      if (child.connected) child.disconnect();
+      const [code] = await exited;
+      if (code !== 0) throw new Error(`Holder exited with code ${code}`);
+    },
+  };
+}
```

---

### Incident Patch 2: `b1913792` (2026-12-14)
**Commit Message**: fix(wallet): validate new entries before changing the vault (#257)

Signed-off-by: vAPI Development <[REDACTED_EMAIL]>
Co-authored-by: vAPI Development <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -27,6 +27,10 @@ sentence under it is the summary shown on the
 - Agent linking rejects non-string labels before requesting approval. Only the
   command line suggests passing `--label` when a label is invalid.
 
+- Creating or importing an account with an invalid wallet label or spend cap
+  now fails before the vault changes. A rejected request could previously
+  leave an account that appeared after reopening the wallet.
+
 ## 0.21.1 - 2026-12-14
 
 Agent links no longer drop after a token refresh whose answer the client failed to keep, and vAPI homes that share one OS secret store entry no longer send each other's refresh tokens.
```

**File**: `packages/core/src/wallet/wallet-store.test.ts` (modified, +38/-0)
```diff
@@ -583,6 +583,44 @@ describe("wallet selection", () => {
 });
 
 describe("wallet store", () => {
+  describe.each(["create", "importKey"] as const)("%s entry validation", (method) => {
+    it.each([
+      { reason: "non-string label", options: { label: null as unknown as string } },
+      { reason: "long label", options: { label: "a".repeat(81) } },
+      {
+        reason: "invalid spend cap",
+        options: { spendCaps: { ...DEFAULT_SPEND_CAPS, perCallAtomic: "-1" } },
+      },
+    ])("leaves the vault and registry unchanged on rejection ($reason)", async ({ options }) => {
+      const home = await makeHome();
+      const store = await openStore(home);
+      await store.create("main", { phrase: TEST_PHRASE });
+      const snapshot = () =>
+        Promise.all(["vault.json", "wallets.json"].map((file) => readFile(join(home, file))));
+      const before = await snapshot();
+      await expect(
+        method === "create"
+          ? store.create("new", options)
+          : store.importKey("new", PRIVATE_KEY, options),
+      ).rejects.toThrow();
+      expect((await openStore(home)).has("new")).toBe(false);
+      const after = await snapshot();
+      expect(after.every((bytes, index) => bytes.equals(before[index]!))).toBe(true);
+    });
+
+    it("does not initialize a vault for an invalid first entry", async () => {
+      const home = await makeHome();
+      const store = await openStore(home);
+      const options = { label: "a".repeat(81) };
+      await expect(
+        method === "create"
+          ? store.create("first", { ...options, phrase: TEST_PHRASE })
+          : store.importKey("first", PRIVATE_KEY, options),
+      ).rejects.toThrow();
+      await expect(stat(join(home, "vault.json"))).rejects.toMatchObject({ code: "ENOENT" });
+    });
+  });
+
   it("retires the cached key on registry refresh and clears it after both signer constructions finish", async () => {
     const home = await makeHome();
     const server = await openStore(home);
```

**File**: `packages/core/src/wallet/wallet-store.ts` (modified, +7/-11)
```diff
@@ -537,6 +537,7 @@ export class WalletStore {
       async () => {
         await this.reload();
         const path = await this.prepareNewWallet(nameToCreate);
+        const entry = this.newEntry(options);
         const { account, recoveryPhrase } = await this.withVault(
           { create: true, ...(options.phrase === undefined ? {} : { phrase: options.phrase }) },
           async ({ vault, created }) => {
@@ -559,7 +560,7 @@ export class WalletStore {
             };
           },
         );
-        const entry = await this.registerWallet(nameToCreate, options);
+        await this.registerWallet(nameToCreate, entry);
         return {
           name: nameToCreate,
           path,
@@ -586,6 +587,7 @@ export class WalletStore {
       async () => {
         await this.reload();
         const path = await this.prepareNewWallet(nameToImport);
+        const entry = this.newEntry(options);
         const account = await this.withVault({ create: true }, async ({ vault }) => {
           try {
             await vault.importAccount(nameToImport, validated);
@@ -597,7 +599,7 @@ export class WalletStore {
           }
           return await vault.signer(nameToImport);
         });
-        const entry = await this.registerWallet(nameToImport, options);
+        await this.registerWallet(nameToImport, entry);
         return { name: nameToImport, path, entry, account };
       },
     );
@@ -1321,13 +1323,12 @@ export class WalletStore {
   }
 
   private newEntry(options: { label?: string; spendCaps?: SpendCaps }): WalletEntry {
+    const { label } = options;
     return walletEntrySchema.parse({
       createdAt: this.now().toISOString(),
       spendCaps: options.spendCaps ?? { ...DEFAULT_SPEND_CAPS },
       ceilingAtomic: DEFAULT_CEILING_ATOMIC.toString(),
-      ...(options.label === undefined || options.label.trim().length === 0
-        ? {}
-        : { label: options.label }),
+      ...(label === undefined || (typeof label === "string" && !label.trim()) ? {} : { label }),
     });
   }
 
@@ -1345,16 +1346,11 @@ export class WalletStore {
     return path;
   }
 
-  private async registerWallet(
-    name: string,
-    options: { label?: string; spendCaps?: SpendCaps },
-  ): Promise<WalletEntry> {
-    const entry = this.newEntry(options);
+  private async registerWallet(name: string, entry: WalletEntry): Promise<void> {
     await this.update((registry) => {
       registry.wallets[name] = entry;
       registry.default ??= name;
     });
-    return entry;
   }
 
   private get vaultPath(): string {
```

---

### Incident Patch 3: `b32a0df7` (2026-12-23)
**Commit Message**: fix(core): skip the ceiling sweep when its destination is the account itself (#288)

An account linked to an owner whose wallet is the account itself has its
own address as the sweep destination. The transfer layer refuses that
transfer before anything is signed, so every automatic sweep ended as a
failed attempt with an audit failure line, again after each 10-minute
guard.

The sweep now ends as skipped with the reason own_wallet once the
destination is known, and a planned sweep to the account's own address is
cleared. A sweep that was already signed still resumes to its stored
destination, and an account with a swarm treasury sweeps to it as before.

Signed-off-by: vAPI Development <[REDACTED_EMAIL]>
Co-authored-by: vAPI Development <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -22,6 +22,7 @@ sentence under it is the summary shown on the
 
 ### Fixed
 
+- Automatic ceiling sweeps skip accounts whose sweep destination is their own wallet.
 - `--help` and `-h` show usage for every CLI command and verb without running it. A standalone `-h` now opens help even where a command accepts free text. `vapi claude --help` and `vapi codex --help` show the launcher's usage; a help flag after the tool's own arguments is still forwarded to the tool.
 - `vapi report --send`, `vapi task fund` and local `tasks.fund` honor `allowPrivateNetwork` when uploading a report or funding Tasks escrow with x402. Previously, a proxy DNS answer could block those requests even with the setting enabled.
 - Local MCP `docs.search` and `docs.read`, and the SDK's documentation, Router and linked-account requests now use the configured network policy. Previously, their fallback transport still blocked private DNS answers.
```

**File**: `docs/wallet.md` (modified, +1/-1)
```diff
@@ -322,7 +322,7 @@ The first command prints the current values and where they come from. Raising ei
 
 Every option of one command is checked before anything is stored, so a command with one invalid option changes nothing, and every stored change is written to `audit.log`. A limit above 1,000,000 USD is refused. A `--max-per-task` above the live size limit of the Tasks contract on Base (5,000 USDC today) is stored, with a note that it has no effect above that limit; the note is skipped when the limit cannot be read.
 
-An account keeps a small working balance. After a settled paid call and whenever the status screen opens, the client attempts an automatic ceiling sweep to the linked owner, or to the treasury for a swarm member. Excess below 0.10 USDC is not swept. The per-day spend cap is the floor, so a 5 USDC ceiling with an 8 USDC daily cap sweeps down to 8 USDC.
+An account keeps a small working balance. After a settled paid call and whenever the status screen opens, the client attempts an automatic ceiling sweep to the linked owner, or to the treasury for a swarm member. When the sweep would return funds to the account's own wallet, the client skips it. Excess below 0.10 USDC is not swept. The per-day spend cap is the floor, so a 5 USDC ceiling with an 8 USDC daily cap sweeps down to 8 USDC.
 
 The ceiling is 5 USDC for new and existing accounts unless the terminal sets another value. `--ceiling off` disables automatic sweeps.
 
```

**File**: `packages/core/src/pay/ceiling.test.ts` (modified, +164/-2)
```diff
@@ -638,6 +638,167 @@ describe("ceiling sweep", () => {
     expect(ceilingFloorApplies(null, 8_000_000n)).toBe(false);
   });
 
+  it("skips a new sweep to its own wallet without attempting a transfer or auditing a failure", async () => {
+    const fixture = await makeFixture({ owner: ACCOUNT_ADDRESS });
+    const transfer = vi.fn<CeilingTransfer>(async () => {
+      throw new TransferError("recipient_not_allowed", "The recipient is the sending account.");
+    });
+    const warn = vi.fn();
+    const updatePending = vi.spyOn(fixture.store, "updateCeilingSweepPending");
+
+    const result = await sweepAboveCeiling({
+      ...fixture.args,
+      balanceReader: balanceReader(6_000_000n),
+      transfer,
+      warn,
+    });
+
+    expect.soft(result).toEqual({ account: "agent", status: "skipped", reason: "own_wallet" });
+    expect.soft(transfer).not.toHaveBeenCalled();
+    expect.soft(await readAuditLog(fixture.home)).toEqual([]);
+    expect.soft(updatePending).not.toHaveBeenCalled();
+    expect(warn).not.toHaveBeenCalled();
+    expect(fixture.store.ceilingSweepPending("agent")).toBeUndefined();
+  });
+
+  it.each([
+    { destination: "its own wallet", target: ACCOUNT_ADDRESS },
+    { destination: "its own wallet in a legacy plan", target: undefined },
+    { destination: "a former treasury", target: TREASURY },
+  ])("clears a pending plan to $destination and skips a self sweep", async ({ target }) => {
+    const fixture = await makeFixture({ owner: ACCOUNT_ADDRESS });
+    await fixture.store.updateCeilingSweepPending("agent", () => ({
+      owner: ACCOUNT_ADDRESS,
+      ...(target === undefined ? {} : { target }),
+      amountAtomic: "1000000",
+      nonce: `0x${"77".repeat(32)}`,
+      createdAt: new Date(NOW).toISOString(),
+      status: "planned",
+    }));
+    const transfer = vi.fn<CeilingTransfer>(async () => {
+      throw new TransferError("recipient_not_allowed", "The recipient is the sending account.");
+    });
+
+    const result = await sweepAboveCeiling({
+      ...fixture.args,
+      balanceReader: balanceReader(6_000_000n),
+      transfer,
+    });
+
+    expect.soft(result).toEqual({ account: "agent", status: "skipped", reason: "own_wallet" });
+    expect.soft(transfer).not.toHaveBeenCalled();
+    expect.soft(await readAuditLog(fixture.home)).toEqual([]);
+    await fixture.store.reload();
+    expect(fixture.store.ceilingSweepPending("agent")).toBeUndefined();
+  });
+
+  it("sweeps a self-owned member to its resolved treasury", async () => {
+    const fixture = await makeFixture({ owner: ACCOUNT_ADDRESS });
+    const resolveParent = vi.fn(async () => ({ account: "treasury" as const, address: TREASURY }));
+    const transfer = successfulTransfer();
+
+    await expect(
+      sweepAboveCeiling({
+        ...fixture.args,
+        balanceReader: balanceReader(6_000_000n),
+        resolveParent,
+        transfer,
+      }),
+    ).resolves.toMatchObject({ status: "swept", amountUsd: "1" });
+
+    expect(resolveParent).toHaveBeenCalledWith("agent");
+    expect(transfer).toHaveBeenCalledExactlyOnceWith(
+      expect.objectContaining({ to: TREASURY, sweepParent: TREASURY, purpose: "sweep" }),
+    );
+  });
+
+  it.each([
+    { description: "an unknown self sweep", status: "unknown", target: ACCOUNT_ADDRESS },
+    { description: "a journaled self plan", status: "planned", target: ACCOUNT_ADDRESS },
+    { description: "a journaled treasury plan", status: "planned", target: TREASURY },
+  ] as const)(
+    "reconciles $description even when the current target is its own wallet",
+    async ({ status, target }) => {
+      const fixture = await makeFixture({ owner: ACCOUNT_ADDRESS });
+      const nonce = `0x${"77".repeat(32)}` as const;
+      await fixture.store.updateCeilingSweepPending("agent", () => ({
+        owner: ACCOUNT_ADDRESS,
+        target,
+        amountAtomic: "1000000",
+        nonce,
+        createdAt: new Date(NOW).toISOString(),
+        status,
+      }));
+      if (status === "planned") await appendTransferJournal(fixture.home, nonce, target);
+      const transfer = vi.fn<CeilingTransfer>(async (args) => ({
+        ...transferResult(args.from, args.to, args.amountUsd),
+        status: "unknown",
+        nonce,
+        txHash: null,
+      }));
+
+      await expect(sweepAboveCeiling({ ...fixture.args, transfer })).resolves.toMatchObject({
+        status: "unknown",
+        reason: "transfer_unknown",
+      });
+
+      expect(transfer).toHaveBeenCalledExactlyOnceWith(
+        expect.objectContaining({ to: target, resume: nonce }),
+      );
+      expect(fixture.store.ceilingSweepPending("agent")).toMatchObject({
+        target,
+        nonce,
+        status: "unknown",
+      });
+    },
+  );
+
+  it.each(["not_linked", "ceiling_off", "below_threshold", "throttled", "pending_owner_changed"])(
+    "checks %s before resolving a self sweep target",
+    async (reason) => {
+      const fixture = await makeFixture({

```

**File**: `packages/core/src/pay/ceiling.ts` (modified, +5/-1)
```diff
@@ -268,6 +268,7 @@ async function sweepAboveCeilingLocked(args: SweepAboveCeilingArgs): Promise<Cei
       if (reconciled !== undefined) return reconciled;
       pending = undefined;
     }
+    if (sameAddress(target, address)) return skipped(args.account, "own_wallet");
 
     // Network and registry waits above can make the first policy snapshot
     // stale. Reload the cap and balance together immediately before planning
@@ -351,7 +352,10 @@ async function executePendingSweep(input: {
   // receipt exists (or this sweep already returned unknown), only resume.
   const resume = pending.status === "unknown" || hasJournal;
   const storedTarget = getAddress(pending.target ?? owner);
-  if (!resume && !sameAddress(storedTarget, currentTarget)) {
+  if (
+    !resume &&
+    (!sameAddress(storedTarget, currentTarget) || sameAddress(storedTarget, address))
+  ) {
     await clearPendingSweep(args.store, args.account, pending.nonce);
     return undefined;
   }
```

#### Recent Merged Pull Requests:
- **PR #298** (2026-12-29): fix(core): keep the bounty submit rules in one place (@vapi-development)
- **PR #297** (2026-12-29): docs: present the client as the way for agents to use vAPI (@vapi-development)
- **PR #294** (2026-12-23): chore: release 0.23.0 (@vapi-development)
- **PR #293** (2026-12-23): fix(cli): require a person at a terminal to raise existing account limits (@vapi-development)
- **PR #292** (2026-12-23): fix(core): verify account identity and recover interrupted removals (@vapi-development)
- **PR #291** (2026-12-23): fix(core): recover account registrations with their requested limits (@vapi-development)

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

## X. core): preserve unverified file locks and bound recovery

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in vAPI-Network/vapi-network. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `101401ec`: core): preserve unverified file locks and bound recovery. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
- A command waiting for a file lock now keeps the lock in place if it cannot verify who holds it. Recovery stops at the wait deadline.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `101401ec` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
