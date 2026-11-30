# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: karakeep-app-karakeep-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "karakeep-app-karakeep-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T02:54:56.245Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-karakeep-app-karakeep-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [karakeep-app-karakeep-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T02:54:56.245Z`  
> **Learning ID**: `LEARN-EVO-karakeep-app-karakeep-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), F (Design Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from karakeep-app-karakeep-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/karakeep-app-karakeep-learnings.md`  
> **Source**: github ([https://github.com/karakeep-app/karakeep](https://github.com/karakeep-app/karakeep))  
> **Source Version**: `c95ec8a7`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T02:54:41.940Z  
> **Learning ID**: `learn-github-karakeep-app-karakeep`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): karakeep-app/karakeep

> **Canonical Artifact**: `07_PROJECT_LEARNING/karakeep-app-karakeep-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/karakeep-app/karakeep](https://github.com/karakeep-app/karakeep))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-30T02:54:41.934Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `karakeep-app/karakeep`
- **Description**: A self-hostable bookmark-everything app (links, notes and images) with AI-based automatic tagging and full text search
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 30947 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/browser-extension/src/single-file-core.d.ts`
```
/**
 * Type definitions for single-file-core
 */

declare module "single-file-core/single-file.js" {
  export interface SingleFileOptions {
    removeHiddenElements?: boolean;
    removeUnusedStyles?: boolean;
    removeUnusedFonts?: boolean;
    compressHTML?: boolean;
    blockScripts?: boolean;
    blockImages?: boolean;
    saveOriginalURLs?: boolean;
    removeFrames?: boolean;
    removeAlternativeFonts?: boolean;
    removeAlternativeMedias?: boolean;
    removeAlternativeImages?: boolean;
    groupDuplicateImages?: boolean;
    maxResourceSizeEnabled?: boolean;
    maxResourceSize?: number;
  }

  export interface PageData {
    content: string;
    title?: string;
    url?: string;
  }

  export function init(options?: Record<string, unknown>): void;

  export function getPageData(
    options?: SingleFileOptions,
    initOptions?: Record<string, unknown>,
    doc?: Document,
    win?: Window,
  ): Promise<PageData>;
}

```

### Core Architecture Module: `apps/browser-extension/src/utils/ThemeProvider.tsx`
```
import { createContext, useContext, useEffect } from "react";

import usePluginSettings from "./settings";

type Theme = "dark" | "light" | "system";

interface ThemeProviderProps {
  children: React.ReactNode;
}

interface ThemeProviderState {
  theme: Theme;
  setTheme: (theme: Theme) => void;
}

const initialState: ThemeProviderState = {
  theme: "system",
  setTheme: () => null,
};

const ThemeProviderContext = createContext<ThemeProviderState>(initialState);

export function ThemeProvider({ children, ...props }: ThemeProviderProps) {
  const { settings, setSettings } = usePluginSettings();
  const theme = settings.theme;

  useEffect(() => {
    const root = window.document.documentElement;

    const updateIcon = (useDarkModeIcons: boolean) => {
      const iconSuffix = useDarkModeIcons ? "-darkmode.png" : ".png";

      const iconPaths = {
        "16": `logo-16${iconSuffix}`,
        "48": `logo-48${iconSuffix}`,
        "128": `logo-128${iconSuffix}`,
      };
      chrome.action.setIcon({ path: iconPaths });
    };

    const applyThemeAndIcon = () => {
      root.classList.remove("light", "dark");

      let currentTheme: "light" | "dark";
      if (theme === "system") {
        currentTheme = window.matchMedia("(prefers-color-scheme: dark)").matches
          ? "dark"
          : "light";
      } else {
        currentTheme = theme;
      }

      root.classList.add(currentTheme);
      updateIcon(currentTheme === "dark");
    };

    applyThemeAndIcon();
  }, [theme]);

  const value = {
    theme,
    setTheme: (newTheme: Theme) => {
      setSettings((s) => ({ ...s, theme: newTheme }));
    },
  };

  return (
    <ThemeProviderContext.Provider {...props} value={value}>
      {children}
    </ThemeProviderContext.Provider>
  );
}

export const useTheme = () => {
  const context = useContext(ThemeProviderContext);

  if (context === undefined)
    throw new Error("useTheme must be used within a ThemeProvider");

  return context;
};

```

### Core Architecture Module: `apps/browser-extension/src/utils/badgeCache.ts`
```
// Badge count cache helpers
import { getPluginSettings } from "./settings";
import { getApiClient, getQueryClient } from "./trpc";

/**
 * Fetches the bookmark status for a given URL from the API.
 * This function will be used by our cache as the "fetcher".
 * @param url The URL to check.
 * @returns The bookmark id if found, null if not found.
 */
async function fetchBadgeStatus(url: string): Promise<string | null> {
  const api = await getApiClient();
  if (!api) {
    // This case should ideally not happen if settings are correct
    throw new Error("[badgeCache] API client not configured");
  }
  try {
    const data = await api.bookmarks.checkUrl.query({ url });
    return data.bookmarkId;
  } catch (error) {
    console.error(`[badgeCache] Failed to fetch status for ${url}:`, error);
    // In case of API error, return a non-cacheable empty status
    // Propagate so cache treats this as a miss and doesn't store
    throw error;
  }
}

/**
 * Get badge status for a URL using the SWR cache.
 * @param url The URL to get the status for.
 */
export async function getBadgeStatus(url: string): Promise<string | null> {
  const { useBadgeCache, badgeCacheExpireMs } = await getPluginSettings();
  if (!useBadgeCache) return fetchBadgeStatus(url);

  const queryClient = await getQueryClient();
  if (!queryClient) return fetchBadgeStatus(url);

  return await queryClient.fetchQuery({
    queryKey: ["badgeStatus", url],
    queryFn: () => fetchBadgeStatus(url),
    // Keep in memory for twice as long as stale time
    gcTime: badgeCacheExpireMs * 2,
    // Use the user-configured cache expire time
    staleTime: badgeCacheExpireMs,
  });
}

/**
 * Clear badge status cache for a specific URL or all URLs.
 * @param url The URL to clear. If not provided, clears the entire cache.
 */
export async function clearBadgeStatus(url?: string): Promise<void> {
  const queryClient = await getQueryClient();
  if (!queryClient) return;

  if (url) {
    await queryClient.invalidateQueries({ queryKey: ["badgeStatus", url] });
  } else {
    await queryClient.invalidateQueries({ queryKey: ["badgeStatus"] });
  }
  console.log(`[badgeCache] Invalidated cache for: ${url || "all"}`);
}

```

### Core Architecture Module: `apps/browser-extension/src/utils/css.ts`
```
import type { ClassValue } from "clsx";
import { clsx } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

```

### Core Architecture Module: `apps/browser-extension/src/utils/permissions.ts`
```
/**
 * Host-permission helpers for the client-side crawling feature.
 *
 * `<all_urls>` is declared as an *optional* host permission so it isn't granted
 * at install time. It's only needed when the user opts in to client-side
 * crawling (capturing pages in the browser via SingleFile), at which point we
 * ask for it via `chrome.permissions.request()` — which must be called from a
 * user gesture (e.g. flipping the settings switch).
 */

const HOST_PERMISSIONS: chrome.permissions.Permissions = {
  origins: ["<all_urls>"],
};

export function hasHostPermission(): Promise<boolean> {
  return chrome.permissions.contains(HOST_PERMISSIONS);
}

export function requestHostPermission(): Promise<boolean> {
  return chrome.permissions.request(HOST_PERMISSIONS);
}

export function removeHostPermission(): Promise<boolean> {
  return chrome.permissions.remove(HOST_PERMISSIONS);
}

```

### Core Architecture Module: `apps/browser-extension/src/utils/providers.tsx`
```
import { TRPCSettingsProvider } from "@karakeep/shared-react/providers/trpc-provider";

import usePluginSettings from "./settings";
import { ThemeProvider } from "./ThemeProvider";

export function Providers({ children }: { children: React.ReactNode }) {
  const { settings } = usePluginSettings();

  return (
    <TRPCSettingsProvider settings={settings}>
      <ThemeProvider>{children}</ThemeProvider>
    </TRPCSettingsProvider>
  );
}

```

### Core Architecture Module: `apps/browser-extension/src/utils/settings.ts`
```
import React from "react";
import { z } from "zod";

export const DEFAULT_BADGE_CACHE_EXPIRE_MS = 60 * 60 * 1000; // 1 hour
export const DEFAULT_SHOW_COUNT_BADGE = false;

const zSettingsSchema = z.object({
  apiKey: z.string(),
  apiKeyId: z.string().optional(),
  address: z.string().optional().default("https://cloud.karakeep.com"),
  theme: z.enum(["light", "dark", "system"]).optional().default("system"),
  showCountBadge: z.boolean().default(DEFAULT_SHOW_COUNT_BADGE),
  useBadgeCache: z.boolean().default(true),
  badgeCacheExpireMs: z.number().min(0).default(DEFAULT_BADGE_CACHE_EXPIRE_MS),
  customHeaders: z.record(z.string(), z.string()).optional().default({}),
  useSingleFile: z.boolean().default(false),
  singleFileIncludeImages: z.boolean().default(true),
  autoSave: z.boolean().default(true),
});

const DEFAULT_SETTINGS: Settings = {
  apiKey: "",
  address: "https://cloud.karakeep.com",
  theme: "system",
  showCountBadge: DEFAULT_SHOW_COUNT_BADGE,
  useBadgeCache: true,
  badgeCacheExpireMs: DEFAULT_BADGE_CACHE_EXPIRE_MS,
  customHeaders: {},
  useSingleFile: false,
  singleFileIncludeImages: true,
  autoSave: true,
};

export type Settings = z.infer<typeof zSettingsSchema>;

const STORAGE = chrome.storage.sync;

export default function usePluginSettings() {
  const [settings, setSettingsInternal] =
    React.useState<Settings>(DEFAULT_SETTINGS);

  const [isInit, setIsInit] = React.useState(false);

  React.useEffect(() => {
    if (!isInit) {
      getPluginSettings().then((settings) => {
        setSettingsInternal(settings);
        setIsInit(true);
      });
    }
    const onChange = (
      changes: Record<string, chrome.storage.StorageChange>,
    ) => {
      if (changes.settings === undefined) {
        return;
      }
      const parsedSettings = zSettingsSchema.safeParse(
        changes.settings.newValue,
      );
      if (parsedSettings.success) {
        setSettingsInternal(parsedSettings.data);
      }
    };
    STORAGE.onChanged.addListener(onChange);
    return () => {
      STORAGE.onChanged.removeListener(onChange);
    };
  }, []);

  const setSettings = async (s: (_: Settings) => Settings) => {
    const newVal = s(settings);
    await STORAGE.set({ settings: newVal });
  };

  return { settings, setSettings, isLoaded: isInit };
}

export async function getPluginSettings() {
  const parsedSettings = zSettingsSchema.safeParse(
    (await STORAGE.get("settings")).settings,
  );
  if (parsedSettings.success) {
    return parsedSettings.data;
  } else {
    return DEFAULT_SETTINGS;
  }
}

export function subscribeToSettingsChanges(
  callback: (settings: Settings) => void,
) {
  STORAGE.onChanged.addListener((changes) => {
    if (changes.settings === undefined) {
      return;
    }
    const parsedSettings = zSettingsSchema.safeParse(changes.settings.newValue);
    if (parsedSettings.success) {
      callback(parsedSettings.data);
    } else {
      callback(DEFAULT_SETTINGS);
    }
  });
}

```

### Core Architecture Module: `apps/browser-extension/src/utils/singlefile.ts`
```
/**
 * Utilities for SingleFile integration
 */

import { getPluginSettings } from "./settings";

const CAPTURE_TIMEOUT_MS = 60_000;

/**
 * Capture the current page using SingleFile
 */
export async function capturePageWithSingleFile(
  tabId: number,
  opts: { includeImages: boolean },
): Promise<string> {
  const blockImages = !opts.includeImages;
  let response;
  try {
    response = await sendCaptureMessage(tabId, blockImages);
  } catch (e) {
    // Content script not yet present in the tab (e.g. page loaded before the
    // extension was installed or the browser was restarted). Inject on demand
    // and retry.
    const msg = e instanceof Error ? e.message : String(e);
    if (
      !/Could not establish connection|Receiving end does not exist/i.test(msg)
    ) {
      throw e;
    }
    await injectSingleFileContentScript(tabId);
    response = await sendCaptureMessage(tabId, blockImages);
  }

  if (!response.success) {
    throw new Error(response.error || "Failed to capture page");
  }

  return response.html;
}

async function sendCaptureMessage(
  tabId: number,
  blockImages: boolean,
): Promise<{ success: boolean; html: string; error?: string }> {
  return await Promise.race([
    chrome.tabs.sendMessage(tabId, { type: "CAPTURE_PAGE", blockImages }),
    new Promise<never>((_, reject) =>
      setTimeout(
        () =>
          reject(
            new Error(`Capture timed out after ${CAPTURE_TIMEOUT_MS / 1000}s`),
          ),
        CAPTURE_TIMEOUT_MS,
      ),
    ),
  ]);
}

async function injectSingleFileContentScript(tabId: number): Promise<void> {
  const contentScripts = chrome.runtime.getManifest().content_scripts;
  const files = contentScripts?.find((cs) =>
    cs.js?.some((f) => f.includes("singlefile-content-script")),
  )?.js;
  if (!files || files.length === 0) {
    throw new Error("SingleFile content script not declared in manifest");
  }
  // The content script is built as a standalone IIFE (see `standaloneFiles` in
  // vite.config.ts), so it registers its CAPTURE_PAGE listener synchronously
  // and the listener exists once `executeScript` resolves.
  await chrome.scripting.executeScript({ target: { tabId }, files });
}

/**
 * Upload the captured HTML as an asset and return the asset id.
 */
export async function uploadSingleFileAsset(
  html: string,
  title?: string,
): Promise<string> {
  const settings = await getPluginSettings();

  const blob = new Blob([html], { type: "text/html" });
  const filename = sanitizeFilename(title || "page") + ".html";
  const file = new File([blob], filename, { type: "text/html" });

  const formData = new FormData();
  formData.append("file", file);

  const apiUrl = `${settings.address}/api/assets`;

  const headers: HeadersInit = {
    Authorization: `Bearer ${settings.apiKey}`,
  };

  if (settings.customHeaders) {
    Object.entries(settings.customHeaders).forEach(([key, value]) => {
      headers[key] = value;
    });
  }

  const response = await fetch(apiUrl, {
    method: "POST",
    headers,
    body: formData,
  });

  if (!response.ok) {
    const errorText = await response.text();
    throw new Error(`Failed to upload asset: ${response.status} ${errorText}`);
  }

  const { assetId } = (await response.json()) as { assetId: string };
  return assetId;
}

function sanitizeFilename(filename: string): string {
  return filename
    .replace(/[^a-zA-Z0-9-_\s]/g, "_")
    .replace(/\s+/g, "_")
    .substring(0, 100);
}

```

### Core Architecture Module: `apps/browser-extension/src/utils/storagePersister.ts`
```
import {
  PersistedClient,
  Persister,
} from "@tanstack/react-query-persist-client";

export const TANSTACK_QUERY_CACHE_KEY = "tanstack-query-cache-key";

// Declare chrome namespace for TypeScript
declare const chrome: {
  storage: {
    local: {
      set: (items: Record<string, string>) => Promise<void>;
      get: (keys: string | string[]) => Promise<Record<string, string>>;
      remove: (keys: string | string[]) => Promise<void>;
    };
  };
};

/**
 * Creates an AsyncStorage-like interface for Chrome's extension storage.
 *
 * @param storage The Chrome storage area to use (e.g., `chrome.storage.local`).
 * @returns An object that mimics the AsyncStorage interface.
 */
export const createChromeStorage = (
  storage: typeof chrome.storage.local = globalThis.chrome?.storage?.local,
): Persister => {
  // Check if we are in a Chrome extension environment
  if (typeof chrome === "undefined" || !chrome.storage) {
    // Return a noop persister for non-extension environments
    return {
      persistClient: async () => {
        return;
      },
      restoreClient: async () => undefined,
      removeClient: async () => {
        return;
      },
    };
  }

  return {
    persistClient: async (client: PersistedClient) => {
      await storage.set({ [TANSTACK_QUERY_CACHE_KEY]: JSON.stringify(client) });
    },
    restoreClient: async () => {
      const result = await storage.get(TANSTACK_QUERY_CACHE_KEY);
      return result[TANSTACK_QUERY_CACHE_KEY]
        ? JSON.parse(result[TANSTACK_QUERY_CACHE_KEY])
        : undefined;
    },
    removeClient: async () => {
      await storage.remove(TANSTACK_QUERY_CACHE_KEY);
    },
  };
};

```

### Core Architecture Module: `apps/browser-extension/src/utils/trpc.ts`
```
import { QueryClient } from "@tanstack/react-query";
import { persistQueryClient } from "@tanstack/react-query-persist-client";
import { createTRPCClient, httpBatchLink } from "@trpc/client";
import superjson from "superjson";

import type { AppRouter } from "@karakeep/trpc/routers/_app";

import { getPluginSettings } from "./settings";
import { createChromeStorage } from "./storagePersister";

export { useTRPC } from "@karakeep/shared-react/trpc";

let apiClient: ReturnType<typeof createTRPCClient<AppRouter>> | null = null;
let queryClient: QueryClient | null = null;
let currentSettings: {
  address: string;
  apiKey: string;
  badgeCacheExpireMs: number;
  useBadgeCache: boolean;
  customHeaders: Record<string, string>;
} | null = null;

export async function initializeClients() {
  const { address, apiKey, badgeCacheExpireMs, useBadgeCache, customHeaders } =
    await getPluginSettings();

  if (currentSettings) {
    const addressChanged = currentSettings.address !== address;
    const apiKeyChanged = currentSettings.apiKey !== apiKey;
    const cacheTimeChanged =
      currentSettings.badgeCacheExpireMs !== badgeCacheExpireMs;
    const useBadgeCacheChanged =
      currentSettings.useBadgeCache !== useBadgeCache;
    const customHeadersChanged =
      JSON.stringify(currentSettings.customHeaders) !==
      JSON.stringify(customHeaders);

    if (!address || !apiKey) {
      // Invalid configuration, clean
      const persisterForCleanup = createChromeStorage();
      await persisterForCleanup.removeClient();
      cleanupApiClient();
      return;
    }

    if (addressChanged || apiKeyChanged || customHeadersChanged) {
      // Switch context completely → discard the old instance and wipe persisted cache
      const persisterForCleanup = createChromeStorage();
      await persisterForCleanup.removeClient();
      cleanupApiClient();
    } else if ((cacheTimeChanged || useBadgeCacheChanged) && queryClient) {
      // Change the cache policy only → Clean up the data, but reuse the instance
      queryClient.clear();
    }

    // If there is already existing and there is no major change in settings, reuse it
    if (
      queryClient &&
      apiClient &&
      currentSettings &&
      !addressChanged &&
      !apiKeyChanged &&
      !cacheTimeChanged &&
      !useBadgeCacheChanged &&
      !customHeadersChanged
    ) {
      return;
    }
  }

  if (address && apiKey) {
    // Store current settings
    currentSettings = {
      address,
      apiKey,
      badgeCacheExpireMs,
      useBadgeCache,
      customHeaders,
    };

    // Create new QueryClient with updated settings
    queryClient = new QueryClient();

    const persister = createChromeStorage();
    if (useBadgeCache) {
      persistQueryClient({
        queryClient,
        persister,
        // Avoid restoring very old data and bust on policy changes
        maxAge: badgeCacheExpireMs * 2,
        buster: `badge:${address}:${badgeCacheExpireMs}`,
      });
    } else {
      // Ensure disk cache is cleared when caching is disabled
      await persister.removeClient();
    }

    apiClient = createTRPCClient<AppRouter>({
      links: [
        httpBatchLink({
          url: `${address}/api/trpc`,
          headers() {
            return {
              Authorization: `Bearer ${apiKey}`,
              ...customHeaders,
            };
          },
          transformer: superjson,
        }),
      ],
    });
  }
}

export async function getApiClient() {
  if (!apiClient) {
    await initializeClients();
  }
  return apiClient;
}

export async function getQueryClient() {
  // Check if settings have changed and reinitialize if needed
  await initializeClients();
  return queryClient;
}

export function cleanupApiClient() {
  apiClient = null;
  queryClient = null;
  currentSettings = null;
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3423** (2026-11-29): **OPENAI_REASONING_EFFORT is ignored for image inference (image tagging and LLM OCR)**
  *Symptoms*: ### Describe the Bug  NAI_REASONING_EFFORT is sent with text inference but not with image inference. OpenAIInferenceClient.inferFromText puts reasoning_effort in the request; inferFromImage doesn't (packages/shared/inference.ts). So image tagging and OCR_USE_LLM OCR always run at the model's default effort.  With a model that reasons by default, that empties the response. I run Gemma 4 (gemma4:12b) through Ollama's OpenAI-compatible endpoint with OPENAI_REASONING_EFFORT=none. Text bookmarks tag fine, using under 50 output tokens. Image bookmarks fail:  ``` [inference] inference job failed: Error: Got no message content from OpenAI: the model hit the output token limit (INFERENCE_MAX_OUTPUT_TOKENS) before producing an answer. ```  Sending the same image request by hand: without reasoning_effort it used all 1,024 tokens reasoning (33 s) and returned nothing; with reasoning_effort: "none" it returned 12 tags in 82 tokens (4 s).  ### Steps to Reproduce  1. Configure OPENAI_BASE_URL to an endpoint serving a reasoning model, plus OPENAI_REASONING_EFFORT=none, INFERENCE_MAX_OUTPUT_TOKENS=1024. 2. Save a text bookmark: tagged. 3. Upload an image: tagging fails with the error above (and with OCR_USE_LLM=true, OCR fails the same way).  ### Expected Behaviour  Image requests honour OPENAI_REASONING_EFFORT like text requests.  ### Screenshots or Additional Context  #3206 is the same gap on the other client: the Ollama client sends no think field at all. It suggests Ollama's /v1 endpoint 

- **Issue #3410** (2026-11-24): **App: Connection fails with trusted self-signed certificate**
  *Symptoms*: ### Describe the Bug  Karakeep iOS app cannot connect to my self-hosted server within my network. The connection test reports:  > Network connection failed: The Internet connection appears to be offline.  Server address configured in the app: `https://keep.home`  The same URL opens successfully in Safari on the iPhone. The server uses a self-signed TLS certificate that is trusted on iOS.   ### Steps to Reproduce  1. Configure the iOS app with `https://keep.home` (Karakeep instance running). 2. Run the connection test. 3. Observe that the test fails with the error above. 4. Open `https://keep.home` in Safari on the same iPhone; it loads successfully.  ### Expected Behaviour  The app should connect to the server, or show a diagnostic error that identifies the cause, such as a TLS certificate or hostname validation failure.   ### Screenshots or Additional Context  - The server is self-hosted. - The certificate is self-signed and trusted on iOS. - The configured address is `https://keep.home`. - Connection test output: `Network connection failed: The Internet connection appears to be offline.`  ### Device Details  iPhone 17 Pro, iOS 27.2.1  ### Exact Karakeep Version  v1.15.3  ### Environment Details  _No response_  ### Debug Logs  _No response_  ### Have you checked the troubleshooting guide?  - [x] I have checked the troubleshooting guide and I haven't found a solution to my problem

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

### Incident Patch 1: `8568b936` (2026-11-29)
**Commit Message**: test: fix three flaky tests that fail main intermittently

- highlights e2e: the View options menu hands the focus back to its button
  after it closes. When that lands in the middle of the drag, Chromium
  cancels the text selection, so wait for the focus to return first.
- lists e2e: inviting before the collaborators query has loaded folds the
  post-invite refetch into the initial fetch, so the invitee never shows.
  Wait for the owner's row before inviting.
- auth: the per-email login limit test makes 51 sign-ins, each hashing a
  password, which can outlast the default 5s timeout on slow CI runners.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `apps/web/server/auth.test.ts` (modified, +3/-1)
```diff
@@ -679,6 +679,8 @@ describe("rate limiting", () => {
     expect((await attempt(10)).status).toBe(429);
   });
 
+  // 51 sign-ins, each hashing a password, can outlast the default 5s timeout on
+  // slow CI runners.
   test("limits login attempts per email across client IPs", async () => {
     const { call } = await setupWithRateLimits();
     const attempt = (i: number) =>
@@ -694,7 +696,7 @@ describe("rate limiting", () => {
       expect((await attempt(i)).status).toBe(401);
     }
     expect((await attempt(50)).status).toBe(429);
-  });
+  }, 30000);
 
   test("limits password reset requests per email, even without an IP", async () => {
     const { call } = await setupWithRateLimits();
```

**File**: `packages/e2e_tests/tests/web/highlights.test.ts` (modified, +8/-0)
```diff
@@ -76,6 +76,14 @@ async function openReaderView(page: Page, bookmarkId: string) {
     .click();
   await page.getByRole("menuitemradio", { name: "Reader view" }).click();
   await expect(page).toHaveURL(/section=cached/);
+  // The closing menu hands the focus back to its button. Moving the focus in
+  // the middle of a drag cancels the text selection, so wait for it first.
+  await expect(
+    page.getByRole("button", {
+      name: "View options: Reader view",
+      exact: true,
+    }),
+  ).toBeFocused();
   const heading = page.getByRole("heading", { name: READER_TEXT });
   await expect(heading).toBeVisible();
   return heading;
```

**File**: `packages/e2e_tests/tests/web/lists.test.ts` (modified, +3/-0)
```diff
@@ -422,6 +422,9 @@ it("invites a collaborator who accepts and sees the list", async ({ page }) => {
     .getByRole("menuitem", { name: "Manage collaborators", exact: true })
     .click();
   const dialog = page.getByRole("dialog", { name: /Manage collaborators/ });
+  // Inviting before the collaborators have loaded folds the refetch into the
+  // initial (pre-invite) fetch, so the dialog would never show the invitee.
+  await expect(dialog.getByText(owner.email)).toBeVisible();
   await dialog.getByPlaceholder("Enter email address").fill(collaborator.email);
   await dialog.getByPlaceholder("Enter email address").press("Enter");
   await expect(dialog.getByText(collaborator.email)).toBeVisible();
```

---

### Incident Patch 2: `e879dc78` (2026-11-29)
**Commit Message**: fix(workers): share import batches fairly across users (#3448)

* fix(workers): share import batches fairly across users

The import worker picked each batch by ordering every pending staged item
by its session's lastProcessedAt. That tracks sessions, not users, so a
user with three active imports got three turns for everyone else's one.
It also filled a whole batch from a single session, and sorting every
pending row on each loop got slow with large imports (~300ms per batch at
1M pending items).

Batches now go round-robin across users: each user's items are ranked and
the batch takes everyone's first item, then everyone's second, with the
least recently served user first. Only the oldest `limit` pending items
of each active session are considered, read from a new
(importSessionId, status, createdAt) index that replaces the
(importSessionId, status) one, so the cost no longer grows with import
size (~0.7ms per batch on the same data).

The selection moves into selectNextImportBatch so it can be tested
against an in-memory database.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(workers): remember a user's import turn after their session drains

A user's last-served ti

**File**: `apps/workers/workers/importBatchSelection.test.ts` (added, +264/-0)
```diff
@@ -0,0 +1,264 @@
+import { eq, inArray } from "drizzle-orm";
+import { beforeEach, describe, expect, test } from "vitest";
+
+import type { DB } from "@karakeep/db";
+import { getInMemoryDB } from "@karakeep/db/drizzle";
+import {
+  importSessions,
+  importStagingBookmarks,
+  users,
+} from "@karakeep/db/schema";
+
+import { selectNextImportBatch } from "./importBatchSelection";
+
+type SessionStatus = (typeof importSessions.$inferInsert)["status"];
+type StagingStatus = (typeof importStagingBookmarks.$inferInsert)["status"];
+
+const BASE = new Date("2026-01-01T00:00:00.000Z").getTime();
+const at = (seconds: number) => new Date(BASE + seconds * 1000);
+
+let db: DB;
+// staged item id -> owning user id, to check who got served.
+let ownerOf: Map<string, string>;
+
+beforeEach(() => {
+  db = getInMemoryDB(true);
+  ownerOf = new Map();
+});
+
+async function createUser() {
+  const [user] = await db
+    .insert(users)
+    .values({ name: "Test", email: `${crypto.randomUUID()}@test.com` })
+    .returning();
+  return user.id;
+}
+
+async function createSession(
+  userId: string,
+  opts: { status?: SessionStatus; lastProcessedAt?: Date | null } = {},
+) {
+  const [session] = await db
+    .insert(importSessions)
+    .values({
+      name: "import",
+      userId,
+      status: opts.status ?? "running",
+      lastProcessedAt: opts.lastProcessedAt ?? null,
+    })
+    .returning();
+  return session.id;
+}
+
+/** Stages `count` items, one second apart starting at `startAt`, in order. */
+async function stageItems(
+  userId: string,
+  sessionId: string,
+  count: number,
+  opts: { startAt?: number; status?: StagingStatus } = {},
+) {
+  const startAt = opts.startAt ?? 0;
+  const rows = await db
+    .insert(importStagingBookmarks)
+    .values(
+      Array.from({ length: count }, (_, i) => ({
+        importSessionId: sessionId,
+        type: "link" as const,
+        url: `https://example.com/${sessionId}/${i}`,
+        status: opts.status ?? "pending",
+        createdAt: at(startAt + i),
+      })),
+    )
+    .returning({ id: importStagingBookmarks.id });
+  const ids = rows.map((r) => r.id);
+  for (const id of ids) {
+    ownerOf.set(id, userId);
+  }
+  return ids;
+}
+
+/**
+ * Does what the worker does with a selected batch: claims the items (moving
+ * them out of "pending") and stamps their sessions' lastProcessedAt.
+ */
+async function serve(ids: string[], servedAt: Date) {
+  const claimed = await db
+    .update(importStagingBookmarks)
+    .set({ status: "processing", processingStartedAt: servedAt })
+    .where(inArray(importStagingBookmarks.id, ids))
+    .returning({ sessionId: importStagingBookmarks.importSessionId });
+  for (const sessionId of new Set(claimed.map((c) => c.sessionId))) {
+    await db
+      .update(importSessions)
+      .set({ lastProcessedAt: servedAt })
+      .where(eq(importSessions.id, sessionId));
+  }
+}
+
+function countByUser(ids: string[]) {
+  const counts: Record<string, number> = {};
+  for (const id of ids) {
+    const owner = ownerOf.get(id)!;
+    counts[owner] = (counts[owner] ?? 0) + 1;
+  }
+  return counts;
+}
+
+describe("selectNextImportBatch", () => {
+  test("users get an equal share regardless of how many sessions they have", async () => {
+    const userA = await createUser();
+    const userB = await createUser();
+    for (let i = 0; i < 3; i++) {
+      const session = await createSession(userA);
+      await stageItems(userA, session, 20, { startAt: i * 100 });
+    }
+    const sessionB = await createSession(userB);
+    await stageItems(userB, sessionB, 20, { startAt: 1000 });
+
+    const batch = await selectNextImportBatch(db, 10);
+
+    expect(batch).toHaveLength(10);
+    expect(countByUser(batch)).toEqual({ [userA]: 5, [userB]: 5 });
+  });
+
+  test("a single batch is spread across all users with pending items", async () => {
+    const userIds = [
+      await createUser(),
+      await createUser(),
+      await createUser(),
+    ];
+    for (const [i, userId] of userIds.entries()) {
+      const session = await createSession(userId);
+      await stageItems(userId, session, 20, { startAt: i * 100 });
+    }
+
+    const batch = await selectNextImportBatch(db, 10);
+
+    const counts = countByUser(batch);
+    expect(Object.keys(counts).sort()).toEqual([...userIds].sort());
+    for (const userId of userIds) {
+      expect(counts[userId]).toBeGreaterThanOrEqual(3);
+    }
+  });
+
+  test("the least recently served user goes first", async () => {
+    const recent = await createUser();
+    const stale = await createUser();
+    const never = await createUser();
+    await stageItems(
+      recent,
+      await createSession(recent, { lastProcessedAt: at(500) }),
+      5,
+    );
+    await stageItems(
+      stale,
+      await createSession(stale, { lastProcessedAt: at(100) }),
+      5,
+    );
+    await stageItems(never, await createSession(never), 5);
+
+    const batch = await selectNextImportBat
```

**File**: `apps/workers/workers/importBatchSelection.ts` (added, +86/-0)
```diff
@@ -0,0 +1,86 @@
+import { and, asc, eq, inArray, max, sql } from "drizzle-orm";
+import { alias } from "drizzle-orm/sqlite-core";
+
+import type { DB } from "@karakeep/db";
+import { importSessions, importStagingBookmarks } from "@karakeep/db/schema";
+
+/**
+ * Picks the ids of the next pending staged bookmarks to import, round-robin
+ * across users so that every user with pending items gets an equal share of
+ * each batch, no matter how many sessions or items they have.
+ *
+ * - Users take turns: each user's items are ranked, and the batch takes
+ *   everyone's first item, then everyone's second, and so on. Ties go to the
+ *   user served least recently, across all of their sessions.
+ * - Within a user, their least recently served session goes first, and items
+ *   within a session come out oldest first.
+ *
+ * To keep this cheap with large imports, only the oldest `limit` pending items
+ * of each active session are considered (via the
+ * (importSessionId, status, createdAt) index): a user can't get more than
+ * `limit` items in one batch anyway.
+ *
+ * Returns only ids: the caller claims the rows atomically.
+ */
+export async function selectNextImportBatch(
+  db: DB,
+  limit: number,
+): Promise<string[]> {
+  // The oldest `limit` pending items of a session, correlated on the outer
+  // session row. Aliased so it doesn't bind to the outer staging table.
+  const oldest = alias(importStagingBookmarks, "oldest");
+  const oldestPendingOfSession = db
+    .select({ id: oldest.id })
+    .from(oldest)
+    .where(
+      and(
+        eq(oldest.importSessionId, importSessions.id),
+        eq(oldest.status, "pending"),
+      ),
+    )
+    .orderBy(oldest.createdAt)
+    .limit(limit);
+
+  // When the user was last served, across all of their sessions. This can't
+  // be taken from the candidate rows below: a session drops out of those as
+  // soon as it has no pending items left, and the user would then look like
+  // they were never served.
+  const userSession = alias(importSessions, "userSession");
+  const userLastServedAt = db
+    .select({ at: max(userSession.lastProcessedAt) })
+    .from(userSession)
+    .where(eq(userSession.userId, importSessions.userId));
+
+  // drizzle has no window function API, so the rank is an sql fragment.
+  const ranked = db
+    .select({
+      id: importStagingBookmarks.id,
+      createdAt: importStagingBookmarks.createdAt,
+      userRank: sql<number>`ROW_NUMBER() OVER (
+        PARTITION BY ${importSessions.userId}
+        ORDER BY ${importSessions.lastProcessedAt}, ${importStagingBookmarks.createdAt}
+      )`.as("userRank"),
+      userLastServedAt: sql<number | null>`(${userLastServedAt})`.as(
+        "userLastServedAt",
+      ),
+    })
+    .from(importSessions)
+    .innerJoin(
+      importStagingBookmarks,
+      inArray(importStagingBookmarks.id, oldestPendingOfSession),
+    )
+    .where(inArray(importSessions.status, ["pending", "running"]))
+    .as("ranked");
+
+  const rows = await db
+    .select({ id: ranked.id })
+    .from(ranked)
+    .orderBy(
+      asc(ranked.userRank),
+      asc(ranked.userLastServedAt),
+      asc(ranked.createdAt),
+    )
+    .limit(limit);
+
+  return rows.map((r) => r.id);
+}
```

**File**: `apps/workers/workers/importWorker.ts` (modified, +2/-27)
```diff
@@ -29,6 +29,7 @@ import { ImportSessionsService } from "@karakeep/trpc/models/importSessions.serv
 
 import { registry } from "../metrics";
 import { buildImpersonatingTRPCClient } from "../trpc";
+import { selectNextImportBatch } from "./importBatchSelection";
 
 // Prometheus metrics
 const importStagingProcessedCounter = new Counter({
@@ -200,7 +201,7 @@ export class ImportWorker {
 
     // 2. Get candidate IDs with fair scheduling across users
     const batchLimit = Math.min(this.batchSize, availableCapacity);
-    const candidateIds = await this.getNextBatchFairly(batchLimit);
+    const candidateIds = await selectNextImportBatch(db, batchLimit);
 
     if (candidateIds.length === 0) return 0;
 
@@ -321,32 +322,6 @@ export class ImportWorker {
     return res[0]?.count ?? 0;
   }
 
-  private async getNextBatchFairly(limit: number): Promise<string[]> {
-    // Query pending item IDs from active sessions, ordered by:
-    // 1. User's last-served timestamp (fairness)
-    // 2. Staging item creation time (FIFO within user)
-    // Returns only IDs - actual rows will be fetched atomically during claim
-    const results = await db
-      .select({
-        id: importStagingBookmarks.id,
-      })
-      .from(importStagingBookmarks)
-      .innerJoin(
-        importSessions,
-        eq(importStagingBookmarks.importSessionId, importSessions.id),
-      )
-      .where(
-        and(
-          eq(importStagingBookmarks.status, "pending"),
-          inArray(importSessions.status, ["pending", "running"]),
-        ),
-      )
-      .orderBy(importSessions.lastProcessedAt, importStagingBookmarks.createdAt)
-      .limit(limit);
-
-    return results.map((r) => r.id);
-  }
-
   private async attachBookmarkToLists(
     caller: Awaited<ReturnType<typeof buildImpersonatingTRPCClient>>,
     session: typeof importSessions.$inferSelect,
```

**File**: `packages/db/drizzle/0098_import_staging_session_status_created_at_idx.sql` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+DROP INDEX `importStaging_session_status_idx`;--> statement-breakpoint
+CREATE INDEX `importStaging_session_status_createdAt_idx` ON `importStagingBookmarks` (`importSessionId`,`status`,`createdAt`);
\ No newline at end of file
```

**File**: `packages/db/drizzle/meta/_journal.json` (modified, +7/-0)
```diff
@@ -687,6 +687,13 @@
       "when": 1794141285242,
       "tag": "0097_assets_highlights_pagination_indexes",
       "breakpoints": true
+    },
+    {
+      "idx": 98,
+      "version": "6",
+      "when": 1795962523563,
+      "tag": "0098_import_staging_session_status_created_at_idx",
+      "breakpoints": true
     }
   ]
 }
\ No newline at end of file
```

**File**: `packages/db/schema.ts` (modified, +2/-1)
```diff
@@ -1122,9 +1122,10 @@ export const importStagingBookmarks = sqliteTable(
     completedAt: integer("completedAt", { mode: "timestamp" }),
   },
   (isb) => [
-    index("importStaging_session_status_idx").on(
+    index("importStaging_session_status_createdAt_idx").on(
       isb.importSessionId,
       isb.status,
+      isb.createdAt,
     ),
     index("importStaging_completedAt_idx").on(isb.completedAt),
     index("importStaging_resultBookmarkId_idx").on(isb.resultBookmarkId),
```

---

### Incident Patch 3: `ff1f44ab` (2026-11-29)
**Commit Message**: chore: add working guidelines to AGENTS.md

Generalize recurring review feedback on agent work into guidelines (keep
changes small, work with the framework, protect compatibility, verify the
actual behavior, preserve product conventions). Also fix stale facts: the
shadcn components path, SQLite as the database, the mobile app description,
the plugins package and the dev:worktree command.

**File**: `AGENTS.md` (modified, +44/-4)
```diff
@@ -8,7 +8,7 @@ Karakeep is a monorepo project managed with Turborepo. It is a "read-it-later" b
 
 - **Frontend:** Next.js, React, TypeScript, Tailwind CSS
 - **Backend:** Hono (a lightweight web framework), tRPC
-- **Database:** Drizzle ORM (likely with a relational database like PostgreSQL or SQLite)
+- **Database:** Drizzle ORM on SQLite
 - **Tooling:** Oxfmt, oxlint, Vitest, pnpm
 
 ## Project Structure
@@ -18,10 +18,10 @@ The project is organized into `apps` and `packages`:
 ### Applications (`apps/`)
 
 - **`web`:** The main web application, built with Next.js.
-- **`browser-extension`:** A browser extension, likely for saving content to karakeep.
+- **`browser-extension`:** The browser extension for saving content to Karakeep (Chrome, Firefox, Safari).
 - **`cli`:** A command-line interface for interacting with the service.
 - **`landing`:** A landing page for the project.
-- **`mobile`:** A mobile application (details unknown).
+- **`mobile`:** The iOS and Android app, built with Expo / React Native.
 - **`mcp`:** The Model Context Protocol (MCP) server to communicate with Karakeep.
 - **`workers`:** Background workers for processing tasks.
 
@@ -31,6 +31,7 @@ The project is organized into `apps` and `packages`:
 - **`db`:** Database schema and migrations, using Drizzle ORM.
 - **`e2e_tests`:** End-to-end tests for the project.
 - **`open-api`:** OpenAPI specifications for the API.
+- **`plugins`:** Pluggable backends (queue, asset store, search, rate limiting, vector store).
 - **`sdk`:** A software development kit for interacting with the API.
 - **`shared`:** Shared code and types between packages.
 - **`shared-react`:** Shared React components and hooks.
@@ -51,9 +52,10 @@ The project is organized into `apps` and `packages`:
 
 ## Other info
 
-- This project uses shadcn/ui. The shadcn components in the web app are in `packages/web/components/ui`.
+- This project uses shadcn/ui. The shadcn components in the web app are in `apps/web/components/ui`.
 - This project uses Tailwind CSS.
 - For the mobile app, we use [expo](https://expo.dev/).
+- Skills in `.agents/skills`: `dev-env` (run web + workers in a worktree and log in as the seeded user) and `fill-translations` (sync locales from English).
 
 ### Common Commands
 
@@ -67,5 +69,43 @@ The project is organized into `apps` and `packages`:
 - `pnpm db:generate --name description_of_schema_change`: db migration after making schema changes
 
 Starting services:
+- `pnpm dev:worktree`: Start web + workers in a git worktree, avoiding port and DB clashes with other worktrees. See the `dev-env` skill.
 - `pnpm web`: Start the web application (this doesn't return, unless you kill it).
 - `pnpm workers`: Starts the background workers (this doesn't return, unless you kill it).
+
+## How to work in this repo
+
+### Keep changes small
+
+- Build the simplest version that solves the problem and is easy to review. If complexity grows, propose cutting scope or corner cases before adding machinery.
+- Keep one concern per change. Leave unrelated code, formatting, copy and translations alone; report unrelated bugs separately.
+- Fix the cause where it belongs. Remove unused code and dependencies instead of adding workarounds around them.
+- Keep the main flow easy to follow. Add helpers, modules, error handling and tracing only when they clarify enough to justify their cost.
+
+### Work with the framework
+
+- Follow the framework's model of the app. If a solution bypasses it, stop and find the intended approach, or propose simplifying the feature.
+- Check official documentation, current releases and reported issues before claiming a limitation or patching a dependency.
+- Reuse existing helpers and standard components. Supply chain risk is real: add a dependency only when it's widely used and actively maintained, and when it's worth the ongoing cost.
+
+### Protect compatibility and production data
+
+- Keep API changes compatible both ways: old mobile and extension clients call new servers, and new clients call old servers. Explain and verify how the change handles both.
+- Design queries for a large multi-tenant SQLite database. Check index use, keep lookups targeted and avoid scans across users or redundant I/O.
+- Check permissions against each role's responsibilities and use the least privilege needed.
+- Make features requiring extra services opt-in through environment variables, preserving existing behavior by default. Keep mobile feature switches server-controlled.
+
+### Verify the actual behavior
+
+- Run the change; passing typechecks is not enough. For bug fixes, reproduce the failure before and verify the behavior after.
+- Match tests to risk. Avoid elaborate mocks or new internal exports for obvious fixes; give new subsystems coverage comparable to existing ones, and exercise core flows with varied scenarios.
+- Supply before/after screenshots for every visual change without being asked, in light and dark mode at desktop and phone widths. Inspec
```

#### Recent Merged Pull Requests:
- **PR #3448** (2026-11-29): fix(workers): share import batches fairly across users (@MohamedBassem)
- **PR #3447** (2026-11-29): docs: split end-user help pages out of the self-hosting docs (@MohamedBassem)
- **PR #3446** (2026-11-29): perf(workers): store the screenshot and PDF while the page is parsed (@MohamedBassem)
- **PR #3445** (2026-11-29): feat(mobile): save links while the server is unreachable (@MohamedBassem)
- **PR #3443** (2026-11-29): fix(workers): decode non-UTF-8 pages correctly when archiving and fetching (@MohamedBassem)
- **PR #3442** (2026-11-29): fix(workers): keep non-UTF-8 pages intact when autoconsent is enabled (@MohamedBassem)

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

## X. test: fix three flaky tests that fail main intermittently

**RULE**:
When implementing operations in `apps/web/server/auth.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in karakeep-app/karakeep. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8568b936`: test: fix three flaky tests that fail main intermittently. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/web/server/auth.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
  // 51 sign-ins, each hashing a password, can outlast the default 5s timeout on
  // slow CI runners.
  }, 30000);
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
  });
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8568b936` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
