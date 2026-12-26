# Domain I — Content & Information Intelligence: Content & Information Intelligence: karakeep-app-karakeep-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "karakeep-app-karakeep-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T12:54:23.768Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-karakeep-app-karakeep-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [karakeep-app-karakeep-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T12:54:23.768Z`  
> **Learning ID**: `LEARN-EVO-karakeep-app-karakeep-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from karakeep-app-karakeep-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/karakeep-app-karakeep-learnings.md`  
> **Source**: github ([https://github.com/karakeep-app/karakeep](https://github.com/karakeep-app/karakeep))  
> **Source Version**: `2cc28986`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T12:54:04.286Z  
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
> **Harvest Timestamp**: 2026-12-26T12:54:04.281Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `karakeep-app/karakeep`
- **Description**: A self-hostable bookmark-everything app (links, notes and images) with AI-based automatic tagging and full text search
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 31511 stars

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
import { getPluginSettings } from "./settings";
import { getApiClient, getQueryClient } from "./trpc";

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
import { getPluginSettings } from "./settings";

const CAPTURE_TIMEOUT_MS = 60_000;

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
- **Issue #3649** (2026-12-25): **Handle chunked message.content arrays from Mistral.**
  *Symptoms*: ### Describe the Bug  I described the bug here with my fix but  I guess the PR review flow is extremely strict. https://github.com/karakeep-app/karakeep/pull/3647  With the new Mistral 5 models, the OpenAI-compatible endpoint returns choices[0].message.content as this array: ([{"type":"thinking",...},{"type":"text","text":"..."}]) rather than a str. extractOpenAIMessageContent would return that as-is, causing parsing issues downstream.  Add a normalizeMessageContent() function that handles the chunking and skips the reasoning block and combines text chunks to return a str.  ### Steps to Reproduce  1. Add mistral-5-nano as the inference model 2. try to generate tags/summary 3. no profit  ### Expected Behaviour  The tags/summary are generated.  ### Screenshots or Additional Context  _No response_  ### Device Details  _No response_  ### Exact Karakeep Version  v0.36.0  ### Environment Details  docker behind caddy  ### Debug Logs  _No response_  ### Have you checked the troubleshooting guide?  - [x] I have checked the troubleshooting guide and I haven't found a solution to my problem

- **Issue #3588** (2026-12-22): **List bookmark count includes archived bookmarks when they are set to be hidden**
  *Symptoms*: ## Describe the Bug  With Settings > Preferences > Archived bookmarks set to "Hide in tags and lists", a list page hides its archived bookmarks, but the count under the list name (and the count next to the list in the sidebar) still includes them. The list says "3 bookmarks" and shows 2, so it looks like a bookmark is missing.  ## Steps to Reproduce  1. In Settings > Preferences, set "Archived bookmarks" to "Hide in tags and lists". 2. Create a manual list and add three bookmarks to it. 3. Archive one of the three. 4. Open the list. The header says "3 bookmarks", but only 2 bookmarks are shown.  ## Expected Behaviour  When archived bookmarks are hidden in lists, the list count only counts the bookmarks the list shows (2 here).  ## Screenshots or Additional Context  The list header says "3 bookmarks" while two bookmarks are shown; the third is archived.  <img width="560" alt="The list header says '3 bookmarks' while two bookmarks are shown; the third is archived." src="https://gist.githubusercontent.com/arnavsharma93/5264fe5444f6a331fa3874a35750d12c/raw/08-list-count-includes-hidden-archived--list-says-3-shows-2.png" />  Likely cause: the count comes from `lists.stats`, which calls `getSize()` in `packages/trpc/models/lists.ts:1162` (smart lists) and `:1232` (manual lists). Neither looks at the user's `archiveDisplayBehaviour`, while the list page (`apps/web/app/dashboard/lists/[listId]/page.tsx:48-51`) passes `archived: false` when it is set to hide. Likely 1 or 2 files, abou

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

### Incident Patch 1: `057dc702` (2026-12-25)
**Commit Message**: fix(inference) Handle chunked message.content arrays from Mistral. (#3662)

* Handle chunked message.content arrays from Mistral.

With the new Mistral 5 models, the OpenAI-compatible endpoint
returns `choices[0].message.content` as this array:
`([{"type":"thinking",...},{"type":"text","text":"..."}])` rather than a
str. `extractOpenAIMessageContent` would return that as-is, causing
parsing issues downstream.

Add a `normalizeMessageContent()` function that handles the chunking
and skips the reasoning block and combines text chunks to return a str.

* Parse OpenAI message content with zod schemas

---------

Co-authored-by: pullfrog[bot] <226033991+pullfrog[bot]@users.noreply.github.com>

**File**: `packages/shared-server/src/inference.test.ts` (modified, +47/-1)
```diff
@@ -153,7 +153,7 @@ describe("OpenAIInferenceClient reasoning_effort", () => {
 });
 
 function completionWith(
-  message: { content: string | null; refusal?: string | null },
+  message: { content: unknown; refusal?: string | null },
   finishReason: string,
 ) {
   return {
@@ -219,6 +219,52 @@ describe("OpenAIInferenceClient response handling", () => {
       client.inferFromImage("ocr", "image/png", "BASE64", { schema: null }),
     ).rejects.toThrow(/refused the request: I can't help with that/);
   });
+
+  const thinkingBlock = {
+    type: "thinking",
+    thinking: [{ type: "text", text: "internal reasoning" }],
+  };
+
+  it("extracts text chunks from array content and skips thinking blocks", async () => {
+    nextResponse = completionWith(
+      {
+        content: [
+          thinkingBlock,
+          { type: "text", text: "Part one. " },
+          { type: "text", text: "Part two." },
+        ],
+      },
+      "stop",
+    );
+    const client = new OpenAIInferenceClient(makeConfig("plain"));
+
+    const res = await client.inferFromText("summarize", { schema: null });
+
+    expect(res.response).toBe("Part one. Part two.");
+  });
+
+  it("reports the output token limit when array content only has thinking blocks", async () => {
+    nextResponse = completionWith({ content: [thinkingBlock] }, "length");
+    const client = new OpenAIInferenceClient(makeConfig("plain"));
+
+    await expect(
+      client.inferFromText("summarize", { schema: null }),
+    ).rejects.toThrow(/INFERENCE_MAX_OUTPUT_TOKENS/);
+  });
+
+  it("handles thinking-only array content with finish_reason stop", async () => {
+    nextResponse = completionWith({ content: [thinkingBlock] }, "stop");
+    const client = new OpenAIInferenceClient(makeConfig("plain"));
+
+    const img = await client.inferFromImage("ocr", "image/png", "BASE64", {
+      schema: null,
+    });
+    expect(img.response).toBe("");
+
+    await expect(
+      client.inferFromText("summarize", { schema: null }),
+    ).rejects.toThrow(/no message content/);
+  });
 });
 
 describe("OllamaInferenceClient abort handling", () => {
```

**File**: `packages/shared-server/src/inference.ts` (modified, +22/-1)
```diff
@@ -286,6 +286,27 @@ export class OpenAIEmbeddingClient implements EmbeddingClient {
   }
 }
 
+const messageContentPartSchema = z
+  .union([
+    z.string(),
+    z.object({
+      type: z.literal("text"),
+      text: z.string(),
+    }),
+  ])
+  .transform((part) => (typeof part === "string" ? part : part.text));
+
+const messageContentSchema = z
+  .union([z.string(), z.array(messageContentPartSchema.catch(""))])
+  .transform((content) =>
+    typeof content === "string" ? content : content.join(""),
+  )
+  .catch("");
+
+function normalizeMessageContent(content: unknown): string {
+  return messageContentSchema.parse(content);
+}
+
 function extractOpenAIMessageContent(
   chatCompletion: OpenAI.Chat.Completions.ChatCompletion,
   opts: { allowEmpty: boolean },
@@ -294,7 +315,7 @@ function extractOpenAIMessageContent(
   if (!choice) {
     throw new Error(`Got no choices in the response from OpenAI`);
   }
-  const content = choice.message.content;
+  const content = normalizeMessageContent(choice.message.content);
   if (content) {
     return content;
   }
```

---

### Incident Patch 2: `2cc28986` (2026-12-26)
**Commit Message**: fix(trpc): require bookmarks:read for list calls that expose bookmarks (#3691)

An API key with only a lists scope could read bookmark data that every
bookmark route refuses it, or make it readable by others.

These calls now also need bookmarks:read when made with an API key:
- previewSmartQuery, getRssToken and regenRssToken
- making any list public, manual or smart
- addCollaborator and merge, which can also expose a private list
- setting a smart list's query on create or edit. It can change what a
  shared list exposes, and list sizes tell which bookmarks match it.

Sessions and full access keys are unaffected. Clearing an RSS token and
making a list private still only need lists:readwrite.

Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `apps/web/lib/i18n/locales/en/translation.json` (modified, +1/-1)
```diff
@@ -534,7 +534,7 @@
           },
           "lists": {
             "label": "Lists",
-            "description": "Manage lists and list membership."
+            "description": "Manage lists and list membership. Sharing and smart lists also need read access to bookmarks."
           },
           "prompts": {
             "label": "Prompts",
```

**File**: `packages/trpc/routers/lists.test.ts` (modified, +137/-1)
```diff
@@ -13,10 +13,11 @@ import {
   tagsOnBookmarks,
 } from "@karakeep/db/schema";
 import { isArchiveOnlyQuery } from "@karakeep/shared/searchQueryParser";
+import type { ZApiKeyScope } from "@karakeep/shared/types/apiKeys";
 import { zNewBookmarkListSchema } from "@karakeep/shared/types/lists";
 
 import type { APICallerType, CustomTestContext } from "../testUtils";
-import { defaultBeforeEach } from "../testUtils";
+import { defaultBeforeEach, getApiKeyCallerForPlainKey } from "../testUtils";
 
 async function createTestBookmark(api: APICallerType) {
   const newBookmarkInput: z.infer<typeof zNewBookmarkRequestSchema> = {
@@ -1843,3 +1844,138 @@ describe("lists.stats", () => {
     expect(b5.id).toBeDefined();
   });
 });
+
+describe("API key scopes", () => {
+  const MATCH_ALL = "is:fav OR -is:fav";
+
+  async function setup({ apiCallers, db }: CustomTestContext) {
+    const owner = apiCallers[0];
+    const bookmarkId = await createTestBookmark(owner);
+    const [manual, target, smart] = await Promise.all([
+      owner.lists.create({ name: "Manual", icon: "📋", type: "manual" }),
+      owner.lists.create({ name: "Target", icon: "📋", type: "manual" }),
+      owner.lists.create({
+        name: "Smart",
+        icon: "🧠",
+        type: "smart",
+        query: "is:fav",
+      }),
+    ]);
+    await owner.lists.addToList({ listId: manual.id, bookmarkId });
+    const { email } = await apiCallers[1].users.whoami();
+
+    const withScopes = async (scopes: ZApiKeyScope[]) => {
+      const { key } = await owner.apiKeys.create({
+        name: scopes.join(),
+        scopes,
+      });
+      return (await getApiKeyCallerForPlainKey(db, key)).lists;
+    };
+
+    // Everything that reads bookmark data or lets others see it.
+    const reads = {
+      previewSmartQuery: (api: APICallerType["lists"]) =>
+        api.previewSmartQuery({ query: MATCH_ALL }),
+      getRssToken: (api: APICallerType["lists"]) =>
+        api.getRssToken({ listId: manual.id }),
+    };
+    const writes = {
+      regenRssToken: (api: APICallerType["lists"]) =>
+        api.regenRssToken({ listId: manual.id }),
+      "publish a manual list": (api: APICallerType["lists"]) =>
+        api.edit({ listId: manual.id, public: true }),
+      "publish a smart list": (api: APICallerType["lists"]) =>
+        api.edit({ listId: smart.id, public: true }),
+      "change a query": (api: APICallerType["lists"]) =>
+        api.edit({ listId: smart.id, query: MATCH_ALL }),
+      "create a smart list": (api: APICallerType["lists"]) =>
+        api.create({
+          name: "All",
+          icon: "🧠",
+          type: "smart",
+          query: MATCH_ALL,
+        }),
+      addCollaborator: (api: APICallerType["lists"]) =>
+        api.addCollaborator({
+          listId: manual.id,
+          email: email!,
+          role: "viewer",
+        }),
+      merge: (api: APICallerType["lists"]) =>
+        api.merge({
+          sourceId: manual.id,
+          targetId: target.id,
+          deleteSourceAfterMerge: false,
+        }),
+    };
+    return { owner, bookmarkId, manual, smart, withScopes, reads, writes };
+  }
+
+  test<CustomTestContext>("lists scopes alone can't read or expose bookmarks", async (ctx) => {
+    const { owner, manual, smart, withScopes, reads, writes } =
+      await setup(ctx);
+    const readKey = await withScopes(["lists:read"]);
+    const writeKey = await withScopes(["lists:readwrite"]);
+
+    for (const [name, call] of Object.entries(reads)) {
+      await expect(call(readKey), name).rejects.toThrow(/bookmarks:read/);
+    }
+    for (const [name, call] of Object.entries({ ...reads, ...writes })) {
+      await expect(call(writeKey), name).rejects.toThrow(/bookmarks:read/);
+    }
+
+    // Nothing was written before the calls were rejected.
+    const { lists } = await owner.lists.list();
+    expect(lists).toHaveLength(3);
+    expect(lists.some((l) => l.public)).toBe(false);
+    expect(lists.find((l) => l.id === smart.id)?.query).toBe("is:fav");
+    expect(await owner.lists.getRssToken({ listId: manual.id })).toEqual({
+      token: null,
+    });
+  });
+
+  test<CustomTestContext>("bookmarks:read on top of the lists scope is enough", async (ctx) => {
+    const { withScopes, reads, writes } = await setup(ctx);
+    const readKey = await withScopes(["lists:read", "bookmarks:read"]);
+    const writeKey = await withScopes(["lists:readwrite", "bookmarks:read"]);
+
+    for (const [name, call] of Object.entries(reads)) {
+      await expect(call(readKey), name).resolves.toBeDefined();
+    }
+    for (const [name, call] of Object.entries(writes)) {
+      await expect(call(readKey), name).rejects.toThrow(/lists:readwrite/);
+      await expect(call(writeKey), name).resolves.not.toThrow();
+    }
+  });
+
+  test<CustomTestContext>("full access keys and sessions aren't affected", async (ctx) => {
+    const { owner, withScopes, reads, writes } = await setup(ctx);
+    const fullKey = await withSco
```

**File**: `packages/trpc/routers/lists.ts` (modified, +34/-7)
```diff
@@ -1,6 +1,7 @@
-import { experimental_trpcMiddleware } from "@trpc/server";
+import { experimental_trpcMiddleware, TRPCError } from "@trpc/server";
 import { z } from "zod";
 
+import { apiKeyScopesGrantScope } from "@karakeep/shared/types/apiKeys";
 import {
   zBookmarkListSchema,
   zEditBookmarkListSchemaWithValidation,
@@ -10,7 +11,7 @@ import {
 
 import { addLogFields, logEvent } from "@karakeep/shared-server";
 
-import type { AuthedContext } from "../index";
+import type { AuthedContext, RequestAuth } from "../index";
 import {
   createEventLogMiddleware,
   createRateLimitMiddleware,
@@ -23,6 +24,25 @@ import { ensureBookmarkOwnership } from "../middlewares/bookmarkAuth";
 
 const listsProcedure = createScopedAuthedProcedure("lists");
 
+function ensureCanReadBookmarks(auth: RequestAuth) {
+  if (
+    auth?.type === "apiKey" &&
+    !apiKeyScopesGrantScope(auth.scopes, "bookmarks:read")
+  ) {
+    throw new TRPCError({
+      code: "FORBIDDEN",
+      message: "API key is missing required scope: bookmarks:read",
+    });
+  }
+}
+
+// For procedures that return bookmark data, or let others see the bookmarks in
+// a list. A lists scope alone must not be a way around the bookmarks scope.
+const listContentsProcedure = listsProcedure.use((opts) => {
+  ensureCanReadBookmarks(opts.ctx.auth);
+  return opts.next();
+});
+
 export const ensureListAtLeastViewer = experimental_trpcMiddleware<{
   ctx: AuthedContext;
   input: { listId: string };
@@ -79,6 +99,10 @@ export const listsAppRouter = router({
     .input(zNewBookmarkListSchema)
     .output(zBookmarkListSchema)
     .mutation(async ({ input, ctx }) => {
+      // The size of a smart list tells which bookmarks match its query.
+      if (input.query !== undefined) {
+        ensureCanReadBookmarks(ctx.auth);
+      }
       const list = await List.create(ctx, input);
       addLogFields<"list.create">({ "list.id": list.id });
       return list.asZBookmarkList();
@@ -89,6 +113,9 @@ export const listsAppRouter = router({
     .use(ensureListAtLeastViewer)
     .use(ensureListAtLeastOwner)
     .mutation(async ({ input, ctx }) => {
+      if (input.public || input.query !== undefined) {
+        ensureCanReadBookmarks(ctx.auth);
+      }
       await ctx.list.update(input);
       if (input.public !== undefined) {
         logEvent({
@@ -100,7 +127,7 @@ export const listsAppRouter = router({
       }
       return ctx.list.asZBookmarkList();
     }),
-  merge: listsProcedure
+  merge: listContentsProcedure
     .input(zMergeListSchema)
     .mutation(async ({ input, ctx }) => {
       const [sourceList, targetList] = await Promise.all([
@@ -197,7 +224,7 @@ export const listsAppRouter = router({
     .query(async ({ ctx }) => {
       return { stats: await List.getAllSizes(ctx) };
     }),
-  previewSmartQuery: listsProcedure
+  previewSmartQuery: listContentsProcedure
     .input(z.object({ query: z.string().min(1) }))
     .output(
       z.object({
@@ -212,7 +239,7 @@ export const listsAppRouter = router({
     }),
 
   // Rss endpoints
-  regenRssToken: listsProcedure
+  regenRssToken: listContentsProcedure
     .input(
       z.object({
         listId: z.string(),
@@ -240,7 +267,7 @@ export const listsAppRouter = router({
     .mutation(async ({ ctx }) => {
       await ctx.list.clearRssToken();
     }),
-  getRssToken: listsProcedure
+  getRssToken: listContentsProcedure
     .input(
       z.object({
         listId: z.string(),
@@ -258,7 +285,7 @@ export const listsAppRouter = router({
     }),
 
   // Collaboration endpoints
-  addCollaborator: listsProcedure
+  addCollaborator: listContentsProcedure
     .input(
       z.object({
         listId: z.string(),
```

---

### Incident Patch 3: `7d3e842d` (2026-12-26)
**Commit Message**: fix(web): return to the password form after signing in from a change-password link (#3688)

**File**: `apps/web/app/.well-known/change-password/route.ts` (modified, +3/-1)
```diff
@@ -1,4 +1,6 @@
-const CHANGE_PASSWORD_PATH = "/settings/info#security";
+// Goes through the sign-in page, which sends signed in users straight on and
+// brings everyone else back here after signing in.
+const CHANGE_PASSWORD_PATH = `/signin?redirectUrl=${encodeURIComponent("/settings/info#security")}`;
 
 export function GET() {
   return new Response(null, {
```

**File**: `apps/web/app/.well-known/well-known.test.ts` (modified, +3/-1)
```diff
@@ -25,7 +25,9 @@ describe("well-known routes", () => {
     const response = getChangePassword();
 
     expect(response.status).toBe(302);
-    expect(response.headers.get("Location")).toBe("/settings/info#security");
+    expect(response.headers.get("Location")).toBe(
+      "/signin?redirectUrl=%2Fsettings%2Finfo%23security",
+    );
     expect(response.headers.get("Cache-Control")).toBe("no-store");
   });
 
```

#### Recent Merged Pull Requests:
- **PR #3698** (2026-12-26): fix(web): don't clear a webhook's token when submitting it empty (@MohamedBassem)
- **PR #3691** (2026-12-26): fix(trpc): require bookmarks:read for list calls that expose bookmarks (@MohamedBassem)
- **PR #3690** (2026-12-26): fix(trpc): require full access to delete the account (@MohamedBassem)
- **PR #3688** (2026-12-26): fix(web): return to the password form after signing in from a change-password link (@MohamedBassem)
- **PR #3687** (2026-12-26): fix(mobile): stop the iPad app closing when sharing a file from Edit Details (@MohamedBassem)
- **PR #3685** (2026-12-26): feat(mobile): upload attachments, save files and play videos (@MohamedBassem)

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

## X. inference) Handle chunked message.content arrays from Mistral.

**RULE**:
When implementing operations in `packages/shared-server/src/inference.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in karakeep-app/karakeep. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `057dc702`: inference) Handle chunked message.content arrays from Mistral.. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/shared-server/src/inference.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
  message: { content: unknown; refusal?: string | null },

  const thinkingBlock = {
    type: "thinking",
    thinking: [{ type: "text", text: "internal reasoning" }],
  };

  it("extracts text chunks from array content and skips thinking blocks", async () => {
    nextResponse = completionWith(
      {
        content: [
          thinkingBlock,
          { type: "text", text: "Part one. " },
          { type: "text", text: "Part two." },
        ],
      },
      "stop",
    );
    const client = new OpenAIInferenceClient(makeConfig("plain"));

    const res = await client.inferFromText("summarize", { schema: null });

    expect(res.response).toBe("Part one. Part two.");
  });

  it("reports the output token limit when array content only has thinking blocks", async () => {
    nextResponse = completionWith({ content: [thinkingBlock] }, "length");
    const client = new OpenAIInferenceClient(makeConfig("plain"));

    await expect(
      client.inferFromText("summarize", { schema: null }),
    ).rejects.toThrow(/INFERENCE_MAX_OUTPUT_TOKENS/);
  });

  it("handles thinking-only array content with finish_reason stop", async () => {
    nextResponse = completionWith({ content: [thi
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
  message: { content: string | null; refusal?: string | null },
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `057dc702` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
