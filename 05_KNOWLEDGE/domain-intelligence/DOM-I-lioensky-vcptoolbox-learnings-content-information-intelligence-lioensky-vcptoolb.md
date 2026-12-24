# Domain I — Content & Information Intelligence: Content & Information Intelligence: lioensky-vcptoolbox-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lioensky-vcptoolbox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T01:54:38.580Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lioensky-vcptoolbox-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lioensky-vcptoolbox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T01:54:38.580Z`  
> **Learning ID**: `LEARN-EVO-lioensky-vcptoolbox-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lioensky-vcptoolbox-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lioensky-vcptoolbox-learnings.md`  
> **Source**: github ([https://github.com/lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox))  
> **Source Version**: `ad613e66`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T01:54:24.462Z  
> **Learning ID**: `learn-github-lioensky-vcptoolbox`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): lioensky/VCPToolBox

> **Canonical Artifact**: `07_PROJECT_LEARNING/lioensky-vcptoolbox-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-24T01:54:24.453Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lioensky/VCPToolBox`
- **Description**: VCP 部署在 AI 模型 API 与前端应用之间，是面向AGI OS开发和探索的工业级基建示范项目。通过统一指令协议、多层级持久化记忆、分布式插件引擎及多 Agent 协作框架，将原本“无状态、无记忆、无工具调用能力”的大语言模型，彻底改造成拥有永久自我意识、物理世界操作权及群体协作智能的完整智能体系统。
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 2490 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, pyproject.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `AdminPanel-Vue/src/composables/useDashboardState.ts`
```
import {
  ref,
  onMounted,
  onUnmounted,
  computed,
  toValue,
  watch,
  type MaybeRefOrGetter,
} from "vue";
import {
  newApiMonitorApi,
  newsApi,
  systemApi,
  weatherApi,
  type NewApiMonitorModelItem,
  type NewApiMonitorSummary,
  type NewApiMonitorTrendItem,
  type ServerLogResponse,
} from "@/api";
import { useAppStore } from "@/stores/app";
import { useRequest } from "@/composables/useRequest";
import { usePolling } from "@/composables/usePolling";
import type { DashboardWeatherDisplay, NewsItem } from "@/dashboard/types";
import { createLogger } from "@/utils/logger";
import { sanitizeExternalUrl } from "@/utils/url";
import type { MemoryProfile, NodeProcessInfo, SystemCpuTemperatureInfo } from "@/types/api.system";

interface PollingController {
  start: () => void;
  stop: () => void;
}

const logger = createLogger("Dashboard");

const MONITOR_INTERVAL = 5000;
const LOG_ACTIVITY_REFRESH_INTERVAL = 30 * 1000;
const WEATHER_REFRESH_INTERVAL = 30 * 60 * 1000;
const NEWS_REFRESH_INTERVAL = 10 * 60 * 1000;
const NEWAPI_REFRESH_INTERVAL = 60 * 1000;
const MAX_ACTIVITY_DATA_POINTS = 60;
const LOG_RETRY_POLICY = {
  maxRetries: 2,
  retryDelayMs: 500,
} as const;
const SYSTEM_MONITOR_COMPONENT_KEYS = ["cpu", "memory", "process", "node-info", "memory-profile"] as const;
const AUTH_CODE_COMPONENT_KEYS = ["process"] as const;
const WEATHER_COMPONENT_KEYS = ["weather"] as const;
const NEWS_COMPONENT_KEYS = ["news"] as const;
const NEWAPI_COMPONENT_KEYS = ["newapi-monitor"] as const;
const ACTIVITY_CHART_COMPONENT_KEYS = ["activity-chart"] as const;

const WEATHER_ICON_MAP: Record<string, string> = {
  "100": "sunny",
  "101": "cloudy",
  "102": "cloudy",
  "103": "partly_cloudy_day",
  "104": "cloud",
  "150": "clear_night",
  "151": "nights_stay",
  "152": "nights_stay",
  "153": "nights_stay",
  "154": "cloud",
  "300": "rainy",
  "301": "rainy",
  "302": "rainy_heavy",
  "303": "rainy_heavy",
  "304": "rainy_heavy",
  "305": "rainy",
  "306": "rainy",
  "307": "rainy_heavy",
  "308": "rainy_heavy",
  "309": "rainy",
  "310": "rainy_heavy",
  "311": "rainy_heavy",
  "312": "rainy_heavy",
  "313": "rainy_heavy",
  "314": "rainy",
  "315": "rainy_heavy",
  "316": "rainy_heavy",
  "317": "rainy_heavy",
  "318": "rainy_heavy",
  "350": "rainy",
  "351": "rainy_heavy",
  "399": "rainy",
  晴: "clear_day",
  多云: "partly_cloudy_day",
  阴: "cloud",
  小雨: "rainy",
  中雨: "rainy",
  大雨: "rainy",
  暴雨: "thunderstorm",
  雷阵雨: "thunderstorm",
  雪: "snowing",
  雾: "foggy",
  霾: "haze",
};

const DEFAULT_WEATHER_ICON = "wb_sunny";

function normalizeLogContent(content: string): string {
  return content.replace(/\r\n/g, "\n");
}

function splitLogChunk(content: string, carry = ""): {
  completeLines: string[];
  displayedLines: string[];
  trailingFragment: string;
} {
  const normalized = normalizeLogContent(content);
  const combined = `${carry}${normalized}`;
  const segments = combined.split("\n");
  const endsWithNewline = combined.endsWith("\n");

  if (endsWithNewline && segments[segments.length - 1] === "") {
    segments.pop();
  }

  const trailingFragment = endsWithNewline ? "" : (segments.pop() ?? "");
  const displayedLines = trailingFragment
    ? [...segments, trailingFragment]
    : segments;

  return {
    completeLines: segments,
    displayedLines,
    trailingFragment,
  };
}

function hasActiveBuiltinComponent(
  activeComponentKeys: ReadonlySet<string>,
  candidateKeys: readonly string[]
) {
  return candidateKeys.some((componentKey) =>
    activeComponentKeys.has(componentKey)
  );
}

export function useDashboardState(
  activeComponentKeys: MaybeRefOrGetter<readonly string[]> = []
) {
  const appStore = useAppStore();
  const animationsEnabled = computed(() => appStore.animationsEnabled);
  const theme = computed(() => appStore.theme);

  const activityCanvas = ref<HTMLCanvasElement | null>(null);

  const { data: systemData, execute: fetchSystemData } =
    useRequest<Awaited<ReturnType<typeof systemApi.getSystemResources>>>(
      (context) =>
        systemApi.getSystemResources(
          {
            signal: context?.signal,
            timeoutMs: 10000,
          },
          { showLoader: false }
        ),
      {
        globalLoadingKey: "dashboard.system-monitor",
      }
    );

  const { data: pm2Data, execute: fetchPM2Data } = useRequest<
    Awaited<ReturnType<typeof systemApi.getPM2Processes>>
  >(
    (context) =>
      systemApi.getPM2Processes(
        {
          signal: context?.signal,
          timeoutMs: 10000,
        },
        { showLoader: false }
      ),
    {
      globalLoadingKey: "dashboard.pm2-processes",
    }
  );

  const { data: memoryProfileData, execute: fetchMemoryProfile } =
    useRequest<Awaited<ReturnType<typeof systemApi.getMemoryProfile>>>(
      (context) =>
        systemApi.getMemoryProfile(
          {
            signal: context?.signal,
            timeoutMs: 10000,
          },
          { showLoader: false }
        ),
      {
        globalLoadingKey: "dashboard.memory-profile",
      }
    );

  const { data: authCodeData, execute: fetchAuthCode } =
    useRequest<Awaited<ReturnType<typeof systemApi.getUserAuthCode>>>(
      (context) =>
        systemApi.getUserAuthCode(
          {
            signal: context?.signal,
            timeoutMs: 10000,
          },
          { showLoader: false }
        ),
      {
        globalLoadingKey: "dashboard.auth-code",
      }
    );

  const cpuUsage = ref(0);
  const cpuPlatform = ref("");
  const cpuArch = ref("");
  const cpuTemperature = ref<SystemCpuTemperatureInfo | null>(null);
  const memUsage = ref(0);
  const memInfo = ref("加载中…");
  const memTotal = ref(0);
  const memUsed = ref(0);
  const vcpMemUsage = ref(0);
  const vcpMemBytes = ref(0);
  const pm2Processes = ref<Awaited<ReturnType<typeof systemApi.getPM2Processes>>>([]);
  const nodeInfo = ref<Partial<NodeProcessInfo>>({});
  const memoryProfile = ref<MemoryProfile | null>(null);
  const userAuthCode = ref("加载中…");
  const weather = ref<DashboardWeatherDisplay>({
    icon: "--",
    temp: null,
    text: "加载中…",
    humidity: null,
    wind: "--",
    pressure: null,
    forecast: [],
  });
  const newsItems = ref<NewsItem[]>([]);
  const newApiMonitorSummary = ref<NewApiMonitorSummary | null>(null);
  const newApiMonitorTrend = ref<NewApiMonitorTrendItem[]>([]);
  const newApiMonitorModels = ref<NewApiMonitorModelItem[]>([]);
  const newApiMonitorStatus = ref<"loading" | "ready" | "unavailable" | "error">("loading");
  const newApiMonitorError = ref("");
  const activityDataPoints = ref<number[]>(new Array(60).fill(0));
  const lastLogCheckTime = ref<Date | null>(null);
  const lastLogOffset = ref(0);
  const pendingLogFragment = ref("");
  const isPageVisible = ref(
    typeof document === "undefined"
      ? true
      : document.visibilityState === "visible"
  );
  const activeBuiltinComponentKeySet = computed(
    () => new Set(toValue(activeComponentKeys))
  );
  const shouldPollSystemMonitor = computed(() =>
    hasActiveBuiltinComponent(
      activeBuiltinComponentKeySet.value,
      SYSTEM_MONITOR_COMPONENT_KEYS
    )
  );
  const shouldLoadAuthCode = computed(() =>
    hasActiveBuiltinComponent(
      activeBuiltinComponentKeySet.value,
      AUTH_CODE_COMPONENT_KEYS
    )
  );
  const shouldPollWeather = computed(() =>
    hasActiveBuiltinComponent(
      activeBuiltinComponentKeySet.value,
      WEATHER_COMPONENT_KEYS
    )
  );
  const shouldPollNews = computed(() =>
    hasActiveBuiltinComponent(
      activeBuiltinComponentKeySet.value,
      NEWS_COMPONENT_KEYS
    )
  );
  const shouldPollNewApiMonitor = computed(() =>
    hasActiveBuiltinComponent(
      activeBuiltinComponentKeySet.value,
      NEWAPI_COMPONENT_KEYS
    )
  );
  const shouldPollActivityChart = computed(() =>
    hasActiveBuiltinComponent(
      activeBuiltinComponentKeySet.value,
      ACTIVITY_CHART_COMPONENT_KEYS
    )
  );

  let activityChartCtx: CanvasRenderingContext2D | null = null;
  let hasMounted = false;
  let authCodeLoadPromise: Promise<void> | null = null;

  async function monitorSystemResources() {
    await Promise.all([fetchSystemData(), fetchPM2Data(), fetchMemoryProfile()]);

    if (systemData.value?.cpu?.usage !== undefined) {
      cpuUsage.value = systemData.value.cpu.usage;
      cpuPlatform.value = systemData.value.nodeProcess?.platform || "";
      cpuArch.value = systemData.value.nodeProcess?.arch || "";
      cpuTemperature.value = systemData.value.cpu.temperature ?? null;
    }

    if (
      systemData.value?.memory?.used !== undefined &&
      systemData.value?.memory?.total !== undefined
    ) {
      const usedGB = systemData.value.memory.used / 1024 / 1024 / 1024;
      const totalGB = systemData.value.memory.total / 1024 / 1024 / 1024;
      memUsage.value = systemData.value.memory.usage;
      memInfo.value = `已用：${usedGB.toFixed(2)} GB / 总共：${totalGB.toFixed(
        2
      )} GB`;
      memTotal.value = systemData.value.memory.total;
      memUsed.value = systemData.value.memory.used;
    }

    if (pm2Data.value) {
      pm2Processes.value = pm2Data.value;
      // VCP 内存 = vcp-main + vcp-admin 两个 PM2 进程的内存总和
      const vcpProcessNames = ["vcp-main", "vcp-admin"];
      const vcpTotalBytes = pm2Data.value
        .filter((proc) => vcpProcessNames.includes(proc.name))
        .reduce((sum, proc) => sum + (proc.memory || 0), 0);
      vcpMemBytes.value = vcpTotalBytes;
      if (systemData.value?.memory?.total && vcpTotalBytes > 0) {
        vcpMemUsage.value =
          (vcpTotalBytes / systemData.value.memory.total) * 100;
      }
    }

    if (systemData.value?.nodeProcess) {
      nodeInfo.value = {
        pid: systemData.value.nodeProcess.pid,
        version: systemData.value.nodeProcess.version,
        memory: systemData.value.nodeProcess.memory,
        uptime: systemData.value.nodeProcess.uptime,
      };
    }

    if (memoryProfileData.value) {
      memoryProfile.value = memoryProfile
```

### Core Architecture Module: `AdminPanel-Vue/src/composables/useMainLayoutState.ts`
```
import { ref } from "vue";
import { useRoute, useRouter } from "vue-router";
import { useMainLayoutControls } from "@/composables/main-layout/useMainLayoutControls";
import { useMainLayoutDomEffects } from "@/composables/main-layout/useMainLayoutDomEffects";
import { useMainLayoutNavigation } from "@/composables/main-layout/useMainLayoutNavigation";
import { useAppStore } from "@/stores/app";

export function useMainLayoutState() {
  const router = useRouter();
  const route = useRoute();
  const appStore = useAppStore();
  const controls = useMainLayoutControls();
  const contentRef = ref<HTMLElement | null>(null);

  const navigation = useMainLayoutNavigation({
    router,
    route,
    appStore,
    closeTransientUi: controls.closeTransientUi,
  });
  const domEffects = useMainLayoutDomEffects({
    route,
    appStore,
    contentRef,
    controls,
  });

  return {
    ...controls,
    ...navigation,
    ...domEffects,
    contentRef,
  };
}

```

### Core Architecture Module: `AdminPanel-Vue/src/composables/useMarkdownRenderer.ts`
```
import { ref, computed } from "vue";
import type * as DOMPurifyModule from "dompurify";
import type * as Marked from "marked";
import type HLJS from "highlight.js";

const MARKDOWN_SANITIZE_OPTIONS: DOMPurifyModule.Config = {
  USE_PROFILES: { html: true },
  FORBID_TAGS: [
    "style",
    "script",
    "iframe",
    "object",
    "embed",
    "form",
    "input",
    "button",
    "textarea",
    "select",
  ],
  FORBID_ATTR: ["style"],
  ALLOW_DATA_ATTR: false,
  ADD_ATTR: ["class"],
};

const PLAIN_TEXT_CODE_LANGUAGES = new Set([
  "",
  "text",
  "txt",
  "plain",
  "plaintext",
  "none",
]);

const VCP_TOOL_PROTOCOL_PATTERN =
  /<<<\[(?:END_)?TOOL_REQUEST(?:_EXP)?\]>>>|「始(?:exp)?」|「末(?:exp)?」/;

export function escapeMarkdownCodeHtml(content: string): string {
  return content
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/\"/g, "&quot;")
    .replace(/'/g, "&#39;");
}

interface MarkdownCodeHighlighter {
  getLanguage(languageName: string): unknown;
  highlight(
    code: string,
    options: { language: string; ignoreIllegals: boolean }
  ): { value: string };
}

export function renderMarkdownCodeBlock(
  code: string,
  language: string,
  highlighter: MarkdownCodeHighlighter | null
): string {
  const safeLanguage = (language || "").trim().split(/\s+/)[0].toLowerCase();

  if (
    !highlighter ||
    PLAIN_TEXT_CODE_LANGUAGES.has(safeLanguage) ||
    VCP_TOOL_PROTOCOL_PATTERN.test(code) ||
    !highlighter.getLanguage(safeLanguage)
  ) {
    return escapeMarkdownCodeHtml(code);
  }

  try {
    return highlighter.highlight(code, {
      language: safeLanguage,
      ignoreIllegals: true,
    }).value;
  } catch (error) {
    console.warn("[useMarkdownRenderer] highlight 失败，回退原文:", error);
    return escapeMarkdownCodeHtml(code);
  }
}

/**
 * Markdown 渲染 Composable
 * 
 * 提供统一的 Markdown 解析和 HTML 消毒功能。
 * 使用懒加载策略，按需导入 marked 和 DOMPurify。
 * 
 * @example
 * ```typescript
 * const { renderedMarkdown, isReady, renderMarkdown } = useMarkdownRenderer();
 * 
 * // 渲染 Markdown（异步）
 * const html = await renderMarkdown('# Hello World');
 * 
 * // 渲染 Markdown（同步，库已加载时）
 * const html = renderMarkdown('# Hello World');
 * ```
 */
export function useMarkdownRenderer() {
  let markedModule: typeof Marked | null = null;
  let dompurifyModule: typeof DOMPurifyModule | null = null;
  let hljsModule: typeof HLJS | null = null;
  const isReady = ref(false);
  const lastRenderedContent = ref("");

  /**
   * 初始化 Markdown 渲染引擎
   * 懒加载 marked、DOMPurify 与 highlight.js（代码块高亮），减少初始包体积
   */
  async function initializeRenderer(): Promise<void> {
    if (isReady.value) {
      return;
    }

    try {
      const [marked, DOMPurify, hljs, markedHighlight] = await Promise.all([
        import("marked"),
        import("dompurify"),
        import("highlight.js"),
        import("marked-highlight"),
      ]);

      markedModule = marked;
      dompurifyModule = DOMPurify;
      hljsModule = (hljs.default ?? hljs) as typeof HLJS;

      // 通过官方 marked-highlight 适配器接入 highlight.js
      // 该适配器会在生成的 <code> 上自动加 hljs / language-xxx class，
      // 内部 token 也都带上 .hljs-keyword / .hljs-string 等类。
      const mh = (markedHighlight as { markedHighlight?: typeof markedHighlight.markedHighlight }).markedHighlight
        ?? (markedHighlight as unknown as { default: typeof markedHighlight.markedHighlight }).default;

      if (typeof mh === "function") {
        markedModule.marked.use(
          mh({
            langPrefix: "hljs language-",
            highlight(code: string, lang: string): string {
              // 围栏代码块首先是“原文展示”区域。纯文本、未标注语言、
              // 未知语言及 VCP 工具协议均不做自动语言猜测，避免 highlight.js
              // 将 <<<[TOOL_REQUEST]>>> 等内容误判成 XML 并拆成额外 span。
              return renderMarkdownCodeBlock(code, lang, hljsModule);
            },
          })
        );
      } else {
        console.warn("[useMarkdownRenderer] marked-highlight 适配器加载失败，代码块将不会高亮");
      }

      isReady.value = true;
    } catch (error) {
      console.error("[useMarkdownRenderer] 初始化失败:", error);
      throw error;
    }
  }

  /**
   * 同步渲染 Markdown 内容为安全的 HTML
   * 要求库已预先加载（isReady 为 true）
   * 
   * @param content - 原始 Markdown 字符串
   * @returns 消毒后的 HTML 字符串
   */
  function renderMarkdownSync(content: string): string {
    if (!content) {
      return "";
    }

    if (!markedModule || !dompurifyModule) {
      console.warn("[useMarkdownRenderer] 渲染引擎未就绪，降级为文本转义输出");
      const escapedHtml = escapeMarkdownCodeHtml(content);
      lastRenderedContent.value = escapedHtml;
      return escapedHtml;
    }

    // 解析 Markdown
    const parsed = markedModule.marked.parse(content);
    const html = typeof parsed === "string" ? parsed : content;
    
    // 消毒 HTML
    const sanitizedHtml = dompurifyModule.default.sanitize(
      html,
      MARKDOWN_SANITIZE_OPTIONS
    );
    
    // 缓存最后渲染结果
    lastRenderedContent.value = sanitizedHtml;
    
    return sanitizedHtml;
  }

  /**
   * 异步渲染 Markdown 内容为安全的 HTML
   * 自动按需加载库，无需预先初始化
   * 
   * @param content - 原始 Markdown 字符串
   * @returns 消毒后的 HTML 字符串
   */
  async function renderMarkdown(content: string): Promise<string> {
    if (!content) {
      return "";
    }

    if (!isReady.value) {
      await initializeRenderer();
    }

    return renderMarkdownSync(content);
  }

  /**
   * 响应式渲染结果
   * 可通过设置 lastRenderedContent.value 触发重新渲染
   */
  const renderedMarkdown = computed(() => lastRenderedContent.value);

  return {
    /** 渲染引擎是否已就绪 */
    isReady,
    /** 最后渲染的 HTML 内容 */
    renderedMarkdown,
    /** 同步渲染 Markdown（要求库已加载） */
    renderMarkdownSync,
    /** 异步渲染 Markdown（自动加载库） */
    renderMarkdown,
    /** 初始化渲染引擎 */
    initializeRenderer,
  };
}

```

### Core Architecture Module: `AdminPanel-Vue/src/dashboard/core/builtinCards.ts`
```
import type { BuiltinDashboardCardContribution } from "@/dashboard/core/types";
import type { useDashboardState } from "@/composables/useDashboardState";
import { discoveredCards } from "@/dashboard/core/builtinComponentMap";

export type DashboardBuiltinState = ReturnType<typeof useDashboardState>;

/**
 * 仪表盘官方核心卡片 + 第三方贡献卡片合并入口。
 *
 * 两类卡片：
 *   1) 官方核心卡（legacy 段）：依赖 `useDashboardState` 注入响应式数据，
 *      在下方 `legacyCards` 数组里手动声明 buildProps；
 *   2) 第三方贡献卡（auto 段）：放在 `components/dashboard/contrib/` 下，
 *      自描述 `cardMeta` 元信息，并通过 `_sdk.ts` 自取数据。
 *
 * 自描述卡片由 [`builtinComponentMap.ts`](./builtinComponentMap.ts) 的
 * `import.meta.glob` 自动发现，零配置即可纳入"管理卡片"目录。
 *
 * 详见：docs/DASHBOARD_CONTRIB_GUIDE.md
 */
export function getBuiltinDashboardCards(
  state: DashboardBuiltinState
): BuiltinDashboardCardContribution[] {
  const legacyCards: BuiltinDashboardCardContribution[] = [
    {
      typeId: "builtin.weather",
      title: "天气预报",
      description: "显示近期天气与简要趋势。",
      source: "builtin",
      singleton: true,
      defaultEnabled: true,
      legacyId: "weather",
      defaultSize: { desktopCols: 6, tabletCols: 6, rows: 14 },
      minSize: { desktopCols: 4, tabletCols: 4, rows: 9 },
      maxSize: { desktopCols: 8, tabletCols: 6, rows: 18 },
      renderer: {
        kind: "builtin",
        componentKey: "weather",
        buildProps: () => ({
          data: state.weather.value,
        }),
      },
    },
    {
      typeId: "builtin.newapi-monitor",
      title: "NewAPI 监控",
      description: "显示模型调用与健康状态。",
      source: "builtin",
      singleton: true,
      defaultEnabled: true,
      legacyId: "newapi-monitor",
      defaultSize: { desktopCols: 6, tabletCols: 6, rows: 20 },
      minSize: { desktopCols: 4, tabletCols: 3, rows: 10 },
      maxSize: { desktopCols: 12, tabletCols: 6, rows: 20 },
      renderer: {
        kind: "builtin",
        componentKey: "newapi-monitor",
        buildProps: () => ({
          summary: state.newApiMonitorSummary.value,
          trendItems: state.newApiMonitorTrend.value,
          models: state.newApiMonitorModels.value,
          status: state.newApiMonitorStatus.value,
          errorMessage: state.newApiMonitorError.value,
        }),
      },
    },
    {
      typeId: "builtin.cpu",
      title: "CPU",
      description: "显示 CPU 使用率与架构信息。",
      source: "builtin",
      singleton: true,
      defaultEnabled: true,
      legacyId: "cpu",
      defaultSize: { desktopCols: 3, tabletCols: 3, rows: 11 },
      minSize: { desktopCols: 3, tabletCols: 3, rows: 7 },
      maxSize: { desktopCols: 6, tabletCols: 6, rows: 16 },
      renderer: {
        kind: "builtin",
        componentKey: "cpu",
        buildProps: () => ({
          usage: state.cpuUsage.value,
          info: "",
          platform: state.cpuPlatform.value,
          arch: state.cpuArch.value,
          temperature: state.cpuTemperature.value,
        }),
      },
    },
    {
      typeId: "builtin.memory",
      title: "内存",
      description: "显示系统内存与 VCP 进程占用。",
      source: "builtin",
      singleton: true,
      defaultEnabled: true,
      legacyId: "memory",
      defaultSize: { desktopCols: 3, tabletCols: 3, rows: 11 },
      minSize: { desktopCols: 3, tabletCols: 3, rows: 7 },
      maxSize: { desktopCols: 6, tabletCols: 6, rows: 16 },
      renderer: {
        kind: "builtin",
        componentKey: "memory",
        buildProps: () => ({
          usage: state.memUsage.value,
          info: state.memInfo.value,
          vcpUsage: state.vcpMemUsage.value,
          memTotal: state.memTotal.value,
          memUsed: state.memUsed.value,
          vcpMemBytes: state.vcpMemBytes.value,
        }),
      },
    },
    {
      typeId: "builtin.memory-profile",
      title: "记忆库内存",
      description: "显示热记忆、TagMemo 矩阵与冷知识库索引的估算内存。",
      source: "builtin",
      singleton: true,
      defaultEnabled: true,
      legacyId: null,
      defaultSize: { desktopCols: 6, tabletCols: 6, rows: 16 },
      minSize: { desktopCols: 4, tabletCols: 3, rows: 10 },
      maxSize: { desktopCols: 12, tabletCols: 6, rows: 24 },
      renderer: {
        kind: "builtin",
        componentKey: "memory-profile",
        buildProps: () => ({
          profile: state.memoryProfile.value,
        }),
      },
    },
    {
      typeId: "builtin.process",
      title: "PM2 进程",
      description: "显示 PM2 进程状态。",
      source: "builtin",
      singleton: true,
      defaultEnabled: true,
      legacyId: "process",
      defaultSize: { desktopCols: 6, tabletCols: 6, rows: 9 },
      minSize: { desktopCols: 4, tabletCols: 3, rows: 9 },
      maxSize: { desktopCols: 12, tabletCols: 6, rows: 20 },
      renderer: {
        kind: "builtin",
        componentKey: "process",
        buildProps: () => ({
          processes: state.pm2Processes.value,
          authCode: state.userAuthCode.value,
          maxDisplay: 20,
        }),
      },
    },
    {
      typeId: "builtin.news",
      title: "新闻",
      description: "显示精选热点新闻。",
      source: "builtin",
      singleton: true,
      defaultEnabled: true,
      legacyId: "news",
      defaultSize: { desktopCols: 6, tabletCols: 5, rows: 20 },
      minSize: { desktopCols: 4, tabletCols: 3, rows: 9 },
      maxSize: { desktopCols: 12, tabletCols: 6, rows: 20 },
      renderer: {
        kind: "builtin",
        componentKey: "news",
        buildProps: () => ({
          items: state.newsItems.value,
        }),
      },
    },
    {
      typeId: "builtin.node-info",
      title: "Node 信息",
      description: "显示当前 Node 进程与运行时信息。",
      source: "builtin",
      singleton: true,
      defaultEnabled: true,
      legacyId: "node-info",
      defaultSize: { desktopCols: 3, tabletCols: 3, rows: 16 },
      minSize: { desktopCols: 3, tabletCols: 3, rows: 7 },
      maxSize: { desktopCols: 6, tabletCols: 6, rows: 16 },
      renderer: {
        kind: "builtin",
        componentKey: "node-info",
        buildProps: () => ({
          info: state.nodeInfo.value,
        }),
      },
    },
    {
      typeId: "builtin.calendar",
      title: "日程",
      description: "显示即将开始的日程。",
      source: "builtin",
      singleton: true,
      defaultEnabled: true,
      legacyId: "calendar",
      defaultSize: { desktopCols: 3, tabletCols: 3, rows: 12 },
      minSize: { desktopCols: 3, tabletCols: 3, rows: 6 },
      maxSize: { desktopCols: 6, tabletCols: 6, rows: 16 },
      renderer: {
        kind: "builtin",
        componentKey: "calendar",
        buildProps: () => ({}),
      },
    },
    {
      typeId: "builtin.activity-chart",
      title: "服务器活跃度",
      description: "展示日志活跃度趋势图。",
      source: "builtin",
      singleton: true,
      defaultEnabled: true,
      legacyId: null,
      defaultSize: { desktopCols: 12, tabletCols: 6, rows: 16 },
      minSize: { desktopCols: 4, tabletCols: 3, rows: 12 },
      maxSize: { desktopCols: 12, tabletCols: 6, rows: 24 },
      renderer: {
        kind: "builtin",
        componentKey: "activity-chart",
        buildProps: () => ({
          setCanvasRef: (element: HTMLCanvasElement | null) => {
            state.activityCanvas.value = element;
          },
        }),
      },
    },
    {
      typeId: "builtin.dream-review",
      title: "梦境监督",
      description: "显示待审核的梦操作。",
      source: "builtin",
      singleton: true,
      defaultEnabled: false,
      legacyId: null,
      defaultSize: { desktopCols: 4, tabletCols: 3, rows: 14 },
      minSize: { desktopCols: 3, tabletCols: 3, rows: 10 },
      maxSize: { desktopCols: 6, tabletCols: 6, rows: 18 },
      renderer: {
        kind: "builtin",
        componentKey: "dream-review",
        buildProps: () => ({}),
      },
    },
    {
      typeId: "builtin.vcp-forum",
      title: "VCP 论坛",
      description: "显示最近有回复或修改的论坛帖子。",
      source: "builtin",
      singleton: true,
      defaultEnabled: false,
      legacyId: null,
      defaultSize: { desktopCols: 4, tabletCols: 3, rows: 14 },
      minSize: { desktopCols: 3, tabletCols: 3, rows: 10 },
      maxSize: { desktopCols: 6, tabletCols: 6, rows: 18 },
      renderer: {
        kind: "builtin",
        componentKey: "vcp-forum",
        buildProps: () => ({}),
      },
    },
  ];

  // ─── 自描述卡片（第三方贡献区 + 任何带有 cardMeta 的官方卡片）──────────
  // 这些卡片不依赖 useDashboardState 注入，自行通过 contrib/_sdk.ts 取数。
  const legacyComponentKeys = new Set(
    legacyCards.map((card) => card.renderer.componentKey)
  );

  const autoCards: BuiltinDashboardCardContribution[] = discoveredCards
    .filter((card) => {
      // 必须有自描述 meta，并且没有被 legacy 段占用相同的 componentKey
      if (!card.meta) {
        return false;
      }
      if (legacyComponentKeys.has(card.componentKey)) {
        // 同名时优先以 legacy 段为准（保持向下兼容）
        return false;
      }
      return true;
    })
    .map((card) => {
      const meta = card.meta!;
      return {
        typeId: meta.typeId,
        title: meta.title,
        description: meta.description,
        source: "builtin",
        singleton: meta.singleton ?? true,
        defaultEnabled: meta.defaultEnabled ?? false,
        legacyId: null,
        defaultSize: meta.defaultSize,
        minSize: meta.minSize,
        maxSize: meta.maxSize,
        renderer: {
          kind: "builtin",
          componentKey: card.componentKey,
          // 第三方/自描述卡片自行管理状态，无需注入 props
          buildProps: () => ({}),
        },
      } satisfies BuiltinDashboardCardContribution;
    });

  return [...legacyCards, ...autoCards];
}

```

### Core Architecture Module: `AdminPanel-Vue/src/dashboard/core/builtinComponentMap.ts`
```
import { defineAsyncComponent, type Component } from "vue";
import type { CardMeta } from "@/components/dashboard/contrib/_types";

/**
 * 仪表盘卡片自动发现机制（基于 Vite import.meta.glob）
 *
 * 扫描两个目录：
 *   - @/components/dashboard/*Card.vue          → 官方核心卡片
 *   - @/components/dashboard/contrib/*Card.vue  → 第三方贡献卡片
 *
 * 文件命名约定：
 *   - 必须以 `Card.vue` 结尾
 *   - componentKey 由文件名前缀自动派生，转小写（如 `CpuCard.vue` → "cpu"）
 *
 * 自描述协议（仅第三方贡献卡片需要）：
 *   - 在 .vue 顶部用普通 `<script lang="ts">`（与 `<script setup>` 共存）
 *     导出名为 `cardMeta` 的常量（类型见 contrib/_types.ts）
 *   - eager glob 在构建期解析 cardMeta，无运行时开销
 *
 * 详见：docs/DASHBOARD_CONTRIB_GUIDE.md
 */

// 异步组件加载器（按需 code-splitting）
const componentLoaders = import.meta.glob<{ default: Component }>([
  "@/components/dashboard/*Card.vue",
  "@/components/dashboard/contrib/*Card.vue",
]);

// 同步抓取每个模块的可选 cardMeta。
// 注意：不能使用 `{ import: "cardMeta" }`，因为官方 legacy 卡片未导出 cardMeta，
// Rolldown/Vite 在生产构建时会把缺失命名导出视为构建错误。
const metaModules = import.meta.glob<{ cardMeta?: CardMeta }>(
  [
    "@/components/dashboard/*Card.vue",
    "@/components/dashboard/contrib/*Card.vue",
  ],
  { eager: true }
);

export interface DiscoveredCard {
  /** 派生自文件名前缀的小写键，例如 CpuCard.vue → "cpu" */
  componentKey: string;
  /** 异步组件，仅在卡片实际渲染时加载 */
  component: Component;
  /** 第三方卡片必须导出的元信息；官方核心卡片可不导出（沿用 builtinCards.ts 集中维护） */
  meta: CardMeta | null;
  /** 来源类别 */
  source: "official" | "contrib";
  /** 原始文件路径，便于调试与"管理卡片"面板展示 */
  path: string;
}

function deriveComponentKey(path: string): string {
  const matched = path.match(/\/([A-Za-z0-9]+)Card\.vue$/);
  if (!matched) {
    return path;
  }
  // 把 PascalCase 文件名转成 kebab-case，例如 NewApiMonitorCard → "newapi-monitor"（保持与官方现有键一致需手工映射）
  // 这里取最简单的"全部小写"策略，保留原大小写区分用 alias 表
  return matched[1].toLowerCase();
}

/**
 * 官方核心卡片的 componentKey 仍然由 builtinCards.ts 显式声明（如 "newapi-monitor"），
 * 此处提供一个手工别名表，把文件名派生的 key 映射到 builtinCards.ts 中使用的官方 key。
 *
 * 第三方贡献卡片不需要写在此表里——它们的 componentKey 直接来自文件名小写形式。
 */
const OFFICIAL_KEY_ALIASES: Record<string, string> = {
  weathercard: "weather",
  newapimonitorcard: "newapi-monitor",
  cpucard: "cpu",
  memorycard: "memory",
  memoryprofilecard: "memory-profile",
  processcard: "process",
  newscard: "news",
  nodeinfocard: "node-info",
  calendarcard: "calendar",
  activitychartcard: "activity-chart",
  dreamreviewcard: "dream-review",
  vcpforumcard: "vcp-forum",
};

function resolveComponentKey(path: string): string {
  const matched = path.match(/\/([A-Za-z0-9]+Card)\.vue$/);
  if (!matched) {
    return deriveComponentKey(path);
  }
  const filenameLower = matched[1].toLowerCase();
  return OFFICIAL_KEY_ALIASES[filenameLower] ?? deriveComponentKey(path);
}

export const discoveredCards: DiscoveredCard[] = Object.entries(componentLoaders).map(
  ([path, loader]) => {
    const componentKey = resolveComponentKey(path);
    const meta = metaModules[path]?.cardMeta ?? null;
    return {
      componentKey,
      component: defineAsyncComponent(loader),
      meta,
      source: path.includes("/contrib/") ? "contrib" : "official",
      path,
    };
  }
);

/**
 * 兼容旧版用法：BuiltinCardHost.vue 仍然按 componentKey 查表渲染。
 * 该映射表由发现结果自动构建，新增官方卡或贡献卡都会自动加入。
 */
export const builtinComponentMap: Record<string, Component> = Object.fromEntries(
  discoveredCards.map((card) => [card.componentKey, card.component])
);

```

### Core Architecture Module: `AdminPanel-Vue/src/dashboard/core/cardRegistry.ts`
```
import type { DashboardCardContribution } from "@/dashboard/core/types";

export class CardRegistry {
  private readonly contributions = new Map<string, DashboardCardContribution>();

  register(card: DashboardCardContribution): void {
    this.contributions.set(card.typeId, card);
  }

  registerMany(cards: readonly DashboardCardContribution[]): void {
    cards.forEach((card) => {
      this.register(card);
    });
  }

  get(typeId: string): DashboardCardContribution | undefined {
    return this.contributions.get(typeId);
  }

  getAll(): DashboardCardContribution[] {
    return [...this.contributions.values()];
  }
}

```

### Core Architecture Module: `AdminPanel-Vue/src/dashboard/core/pluginAssetLoader.ts`
```
const assetPromises = new Map<string, Promise<void>>();

/**
 * 校验插件资源 URL 必须是同源来源：
 *   - 相对路径（不含 scheme/authority），或
 *   - 与当前页面同 origin 的绝对 URL
 * 拒绝任何跨域 URL，避免恶意/被篡改的插件 manifest 通过 publicPath 注入外部脚本。
 */
function assertSameOriginAsset(url: string): void {
  if (typeof url !== "string" || url.length === 0) {
    throw new Error("Plugin asset URL is empty.");
  }

  // 禁止 protocol-relative URL（如 //evil.com/x.js）
  if (url.startsWith("//")) {
    throw new Error(`Refused cross-origin plugin asset: ${url}`);
  }

  // 纯相对或根相对路径：同源
  if (!/^[a-z][a-z0-9+.-]*:/i.test(url)) {
    return;
  }

  if (typeof window === "undefined") {
    throw new Error(`Refused plugin asset with absolute URL in non-browser env: ${url}`);
  }

  const resolved = new URL(url, window.location.href);
  if (resolved.origin !== window.location.origin) {
    throw new Error(`Refused cross-origin plugin asset: ${url}`);
  }
}

function createScriptLoader(url: string): Promise<void> {
  return new Promise<void>((resolve, reject) => {
    const existingScript = document.querySelector<HTMLScriptElement>(
      `script[data-plugin-asset-url="${CSS.escape(url)}"]`
    );

    if (existingScript?.dataset.loaded === "true") {
      resolve();
      return;
    }

    const handleLoad = () => {
      existingScript?.setAttribute("data-loaded", "true");
      resolve();
    };
    const handleError = () => {
      reject(new Error(`Failed to load plugin asset: ${url}`));
    };

    if (existingScript) {
      existingScript.addEventListener("load", handleLoad, { once: true });
      existingScript.addEventListener("error", handleError, { once: true });
      return;
    }

    const script = document.createElement("script");
    script.src = url;
    script.async = true;
    script.dataset.pluginAssetUrl = url;
    script.addEventListener("load", () => {
      script.dataset.loaded = "true";
      resolve();
    }, { once: true });
    script.addEventListener("error", () => {
      reject(new Error(`Failed to load plugin asset: ${url}`));
    }, { once: true });
    document.head.appendChild(script);
  });
}

export function loadPluginAsset(url: string): Promise<void> {
  try {
    assertSameOriginAsset(url);
  } catch (error) {
    return Promise.reject(error);
  }

  const existingPromise = assetPromises.get(url);
  if (existingPromise) {
    return existingPromise;
  }

  const promise = createScriptLoader(url).catch((error: unknown) => {
    assetPromises.delete(url);
    throw error;
  });
  assetPromises.set(url, promise);
  return promise;
}

```

### Core Architecture Module: `AdminPanel-Vue/src/dashboard/core/types.ts`
```
export interface DashboardCardSize {
  desktopCols: number;
  tabletCols: number;
  rows: number;
}

export interface DashboardCardContributionBase {
  typeId: string;
  title: string;
  description: string;
  source: "builtin" | "plugin";
  pluginName?: string;
  singleton: boolean;
  defaultEnabled: boolean;
  legacyId?: string | null;
  defaultSize: DashboardCardSize;
  minSize: DashboardCardSize;
  maxSize: DashboardCardSize;
}

export interface BuiltinCardRenderer {
  kind: "builtin";
  componentKey: string;
  buildProps: (state: Record<string, unknown>) => Record<string, unknown>;
}

export interface BuiltinDashboardCardContribution extends DashboardCardContributionBase {
  source: "builtin";
  renderer: BuiltinCardRenderer;
}

export interface PluginBuiltinDashboardCardContribution extends DashboardCardContributionBase {
  source: "plugin";
  pluginName: string;
  renderer: BuiltinCardRenderer;
}

export interface WebComponentDashboardCardContribution extends DashboardCardContributionBase {
  source: "plugin";
  pluginName: string;
  renderer: {
    kind: "web-component";
    tagName: string;
    publicPath: string;
  };
}

export type DashboardCardContribution =
  | BuiltinDashboardCardContribution
  | PluginBuiltinDashboardCardContribution
  | WebComponentDashboardCardContribution;

export interface DashboardCardInstance {
  instanceId: string;
  typeId: string;
  enabled: boolean;
  order: number;
  size: DashboardCardSize;
  config: Record<string, unknown>;
}

export interface DashboardLayoutStateV2 {
  version: 2;
  instances: DashboardCardInstance[];
  dismissedTypeIds: string[];
}

export type DashboardDropPlacement = "before" | "after";

export const DASHBOARD_LAYOUT_V2_STORAGE_KEY = "dashboard.layout.v2";
export const DASHBOARD_LEGACY_ORDER_STORAGE_KEY = "dashboard.card-order";
export const DASHBOARD_LEGACY_SIZES_STORAGE_KEY = "dashboard.card-sizes";

export const GENERIC_DASHBOARD_CARD_MIN_SIZE: DashboardCardSize = {
  desktopCols: 1,
  tabletCols: 1,
  rows: 4,
};

export const GENERIC_DASHBOARD_CARD_MAX_SIZE: DashboardCardSize = {
  desktopCols: 12,
  tabletCols: 6,
  rows: 60,
};

export function clampDashboardCardSize(
  size: Partial<DashboardCardSize> | undefined,
  fallback: DashboardCardSize,
  minSize: DashboardCardSize,
  maxSize: DashboardCardSize
): DashboardCardSize {
  const desktopCols = clampInteger(
    size?.desktopCols,
    fallback.desktopCols,
    minSize.desktopCols,
    maxSize.desktopCols
  );
  const tabletCols = clampInteger(
    size?.tabletCols,
    Math.min(fallback.tabletCols, desktopCols),
    minSize.tabletCols,
    Math.min(maxSize.tabletCols, desktopCols)
  );
  const rows = clampInteger(size?.rows, fallback.rows, minSize.rows, maxSize.rows);

  return {
    desktopCols,
    tabletCols,
    rows,
  };
}

export function clampInteger(
  value: unknown,
  fallback: number,
  minimum: number,
  maximum: number
): number {
  const numericValue = typeof value === "number" ? value : Number(value);
  if (!Number.isFinite(numericValue)) {
    return fallback;
  }

  return Math.min(maximum, Math.max(minimum, Math.round(numericValue)));
}

export function isPlainObject(value: unknown): value is Record<string, unknown> {
  return typeof value === "object" && value !== null && !Array.isArray(value);
}

```

### Core Architecture Module: `AdminPanel-Vue/src/dashboard/core/useDashboardCatalog.ts`
```
import { computed, type ComputedRef } from "vue";
import type {
  PluginDashboardCardContribution,
  PluginInfo,
} from "@/types/api.plugin";
import { useAppStore } from "@/stores/app";
import { CardRegistry } from "@/dashboard/core/cardRegistry";
import type {
  BuiltinDashboardCardContribution,
  DashboardCardContribution,
} from "@/dashboard/core/types";

function toDashboardContribution(
  card: PluginDashboardCardContribution,
  pluginName: string
): DashboardCardContribution {
  if (card.renderer.kind === "builtin") {
    return {
      ...card,
      source: "plugin",
      pluginName,
      renderer: {
        kind: "builtin",
        componentKey: card.renderer.componentKey,
        buildProps: () => ({}),
      },
    };
  }

  return {
    ...card,
    source: "plugin",
    pluginName,
    renderer: {
      kind: "web-component",
      tagName: card.renderer.tagName,
      publicPath: card.renderer.publicPath,
    },
  };
}

function normalizePluginCards(plugin: PluginInfo): DashboardCardContribution[] {
  if (!plugin.enabled || !Array.isArray(plugin.dashboardCards)) {
    return [];
  }

  return plugin.dashboardCards
    .filter((card): card is PluginDashboardCardContribution => Boolean(card))
    .map((card) => toDashboardContribution(card, card.pluginName || plugin.manifest.name));
}

export function useDashboardCatalog(
  builtinCards: ComputedRef<BuiltinDashboardCardContribution[]>
) {
  const appStore = useAppStore();

  const plugins = computed(() => appStore.plugins as PluginInfo[]);
  const pluginCards = computed<DashboardCardContribution[]>(() =>
    plugins.value.flatMap((plugin) => normalizePluginCards(plugin))
  );
  const cards = computed<DashboardCardContribution[]>(() => [
    ...builtinCards.value,
    ...pluginCards.value,
  ]);
  const registry = computed(() => {
    const nextRegistry = new CardRegistry();
    nextRegistry.registerMany(cards.value);
    return nextRegistry;
  });
  const contributionMap = computed(() => {
    return new Map(cards.value.map((card) => [card.typeId, card] as const));
  });
  const legacyIdMap = computed(() => {
    return new Map(
      cards.value
        .filter((card) => card.legacyId)
        .map((card) => [card.legacyId as string, card] as const)
    );
  });
  const catalogReady = computed(() => appStore.pluginsLoaded);

  return {
    cards,
    catalogReady,
    contributionMap,
    legacyIdMap,
    pluginCards,
    registry,
  };
}

```

### Core Architecture Module: `AdminPanel-Vue/src/dashboard/core/useDashboardLayoutV2.ts`
```
import { computed, watch, type ComputedRef } from "vue";
import { useLocalStorage } from "@/composables/useLocalStorage";
import type { DashboardCardContribution, DashboardCardInstance, DashboardLayoutStateV2 } from "@/dashboard/core/types";
import {
  clampDashboardCardSize,
  DASHBOARD_LAYOUT_V2_STORAGE_KEY,
  DASHBOARD_LEGACY_ORDER_STORAGE_KEY,
  DASHBOARD_LEGACY_SIZES_STORAGE_KEY,
  GENERIC_DASHBOARD_CARD_MAX_SIZE,
  GENERIC_DASHBOARD_CARD_MIN_SIZE,
  isPlainObject,
  type DashboardCardSize,
} from "@/dashboard/core/types";

interface LegacyLayoutSnapshot {
  order: string[];
  sizes: Record<string, Partial<DashboardCardSize>>;
}

interface DashboardResolvedLayout {
  instances: DashboardCardInstance[];
  dismissedTypeIds: string[];
}

function serializeLayout(layout: DashboardLayoutStateV2): string {
  return JSON.stringify(layout);
}

function uniqueStrings(values: readonly string[]): string[] {
  return [...new Set(values.filter((value) => typeof value === "string" && value.trim().length > 0))];
}

function generateInstanceId(): string {
  if (typeof crypto !== "undefined" && typeof crypto.randomUUID === "function") {
    return crypto.randomUUID();
  }

  return `dashboard-${Date.now()}-${Math.random().toString(36).slice(2, 10)}`;
}

function createCardInstance(
  contribution: DashboardCardContribution,
  order: number,
  sizeOverride?: Partial<DashboardCardSize>
): DashboardCardInstance {
  return {
    instanceId: generateInstanceId(),
    typeId: contribution.typeId,
    enabled: true,
    order,
    size: clampDashboardCardSize(
      sizeOverride,
      contribution.defaultSize,
      contribution.minSize,
      contribution.maxSize
    ),
    config: {},
  };
}

function normalizeInstanceOrder(instances: readonly DashboardCardInstance[]): DashboardCardInstance[] {
  return [...instances]
    .sort((left, right) => left.order - right.order)
    .map((instance, index) => ({
      ...instance,
      order: index,
    }));
}

function sanitizeGenericInstance(rawInstance: unknown): DashboardCardInstance | null {
  if (!isPlainObject(rawInstance)) {
    return null;
  }

  const instanceId =
    typeof rawInstance.instanceId === "string" && rawInstance.instanceId.trim().length > 0
      ? rawInstance.instanceId
      : generateInstanceId();
  const typeId =
    typeof rawInstance.typeId === "string" && rawInstance.typeId.trim().length > 0
      ? rawInstance.typeId
      : null;

  if (!typeId) {
    return null;
  }

  const fallbackSize: DashboardCardSize = {
    desktopCols: 6,
    tabletCols: 6,
    rows: 16,
  };

  return {
    instanceId,
    typeId,
    enabled: rawInstance.enabled !== false,
    order: typeof rawInstance.order === "number" ? rawInstance.order : 0,
    size: clampDashboardCardSize(
      isPlainObject(rawInstance.size) ? rawInstance.size : undefined,
      fallbackSize,
      GENERIC_DASHBOARD_CARD_MIN_SIZE,
      GENERIC_DASHBOARD_CARD_MAX_SIZE
    ),
    config: isPlainObject(rawInstance.config) ? rawInstance.config : {},
  };
}

function sanitizeStoredLayoutValue(rawLayout: unknown): DashboardLayoutStateV2 | null {
  if (!isPlainObject(rawLayout)) {
    return null;
  }

  const instances = Array.isArray(rawLayout.instances)
    ? rawLayout.instances
        .map((instance) => sanitizeGenericInstance(instance))
        .filter((instance): instance is DashboardCardInstance => instance !== null)
    : [];
  const dismissedTypeIds = Array.isArray(rawLayout.dismissedTypeIds)
    ? uniqueStrings(rawLayout.dismissedTypeIds)
    : [];

  return {
    version: 2,
    instances: normalizeInstanceOrder(instances),
    dismissedTypeIds,
  };
}

function readLegacyLayoutSnapshot(): LegacyLayoutSnapshot | null {
  if (typeof window === "undefined") {
    return null;
  }

  try {
    const storedOrder = window.localStorage.getItem(DASHBOARD_LEGACY_ORDER_STORAGE_KEY);
    const storedSizes = window.localStorage.getItem(DASHBOARD_LEGACY_SIZES_STORAGE_KEY);
    const parsedOrder = storedOrder ? JSON.parse(storedOrder) : [];
    const parsedSizes = storedSizes ? JSON.parse(storedSizes) : {};

    return {
      order: Array.isArray(parsedOrder)
        ? parsedOrder.filter((item): item is string => typeof item === "string")
        : [],
      sizes: isPlainObject(parsedSizes)
        ? (parsedSizes as Record<string, Partial<DashboardCardSize>>)
        : {},
    };
  } catch {
    return null;
  }
}

function buildDefaultInstances(
  contributions: readonly DashboardCardContribution[],
  dismissedTypeIds: readonly string[]
): DashboardCardInstance[] {
  return contributions
    .filter(
      (contribution) =>
        contribution.defaultEnabled && !dismissedTypeIds.includes(contribution.typeId)
    )
    .map((contribution, index) => createCardInstance(contribution, index));
}

function buildInstancesFromLegacy(
  legacySnapshot: LegacyLayoutSnapshot,
  contributions: readonly DashboardCardContribution[]
): DashboardCardInstance[] {
  const legacyMap = new Map(
    contributions
      .filter((contribution) => contribution.legacyId)
      .map((contribution) => [contribution.legacyId as string, contribution] as const)
  );

  return legacySnapshot.order.flatMap((legacyId, index) => {
    const contribution = legacyMap.get(legacyId);
    if (!contribution) {
      return [];
    }

    return [
      createCardInstance(
        contribution,
        index,
        legacySnapshot.sizes[legacyId]
      ),
    ];
  });
}

function hydrateInstancesWithCatalog(
  instances: readonly DashboardCardInstance[],
  contributions: readonly DashboardCardContribution[]
): DashboardCardInstance[] {
  const contributionMap = new Map(
    contributions.map((contribution) => [contribution.typeId, contribution] as const)
  );
  const seenSingletonTypes = new Set<string>();

  return normalizeInstanceOrder(
    instances.flatMap((instance) => {
      const contribution = contributionMap.get(instance.typeId);
      if (contribution?.singleton) {
        if (seenSingletonTypes.has(instance.typeId)) {
          return [];
        }

        seenSingletonTypes.add(instance.typeId);
      }

      const size = contribution
        ? clampDashboardCardSize(
            instance.size,
            contribution.defaultSize,
            contribution.minSize,
            contribution.maxSize
          )
        : clampDashboardCardSize(
            instance.size,
            instance.size,
            GENERIC_DASHBOARD_CARD_MIN_SIZE,
            GENERIC_DASHBOARD_CARD_MAX_SIZE
          );

      return [
        {
          ...instance,
          size,
          config: isPlainObject(instance.config) ? instance.config : {},
        },
      ];
    })
  );
}

function resolveLayout(
  rawLayout: DashboardLayoutStateV2 | null,
  contributions: readonly DashboardCardContribution[],
  catalogReady: boolean
): DashboardResolvedLayout {
  const storedLayout = sanitizeStoredLayoutValue(rawLayout);
  const dismissedTypeIds = storedLayout?.dismissedTypeIds ?? [];

  let nextInstances = storedLayout?.instances ?? [];

  if (nextInstances.length === 0) {
    if (catalogReady) {
      const legacySnapshot = readLegacyLayoutSnapshot();
      nextInstances =
        legacySnapshot && legacySnapshot.order.length > 0
          ? buildInstancesFromLegacy(legacySnapshot, contributions)
          : buildDefaultInstances(contributions, dismissedTypeIds);
    } else {
      nextInstances = buildDefaultInstances(contributions, dismissedTypeIds);
    }
  }

  const hydratedInstances = hydrateInstancesWithCatalog(nextInstances, contributions);
  const existingTypeIds = new Set(hydratedInstances.map((instance) => instance.typeId));
  const appendedInstances = catalogReady
    ? contributions
        .filter(
          (contribution) =>
            contribution.defaultEnabled &&
            contribution.singleton &&
            !dismissedTypeIds.includes(contribution.typeId) &&
            !existingTypeIds.has(contribution.typeId)
        )
        .map((contribution, index) =>
          createCardInstance(contribution, hydratedInstances.length + index)
        )
    : [];

  return {
    instances: normalizeInstanceOrder([...hydratedInstances, ...appendedInstances]),
    dismissedTypeIds,
  };
}

export function useDashboardLayoutV2(
  contributions: ComputedRef<DashboardCardContribution[]>,
  catalogReady: ComputedRef<boolean>
) {
  const rawLayout = useLocalStorage<DashboardLayoutStateV2 | null>(
    DASHBOARD_LAYOUT_V2_STORAGE_KEY,
    null,
    {
      parser: (value) => sanitizeStoredLayoutValue(JSON.parse(value) as unknown),
      serializer: (value) =>
        value === null
          ? "null"
          : serializeLayout({
              version: 2,
              instances: normalizeInstanceOrder(value.instances),
              dismissedTypeIds: uniqueStrings(value.dismissedTypeIds),
            }),
    }
  );

  const resolvedLayout = computed<DashboardResolvedLayout>(() =>
    resolveLayout(rawLayout.value, contributions.value, catalogReady.value)
  );
  const instances = computed<DashboardCardInstance[]>({
    get: () => resolvedLayout.value.instances,
    set: (nextInstances) => {
      rawLayout.value = {
        version: 2,
        instances: normalizeInstanceOrder(nextInstances),
        dismissedTypeIds: resolvedLayout.value.dismissedTypeIds,
      };
    },
  });

  watch(
    resolvedLayout,
    (nextLayout) => {
      if (!catalogReady.value && rawLayout.value === null) {
        return;
      }

      const normalizedNextLayout: DashboardLayoutStateV2 = {
        version: 2,
        instances: nextLayout.instances,
        dismissedTypeIds: nextLayout.dismissedTypeIds,
      };
      const currentLayout = sanitizeStoredLayoutValue(rawLayout.value);

      if (
        !currentLayout ||
        serializeLayout(currentLayout) !== serializeLayout(normalizedNextLayout)
      ) {
        rawLayout.value = normalizedNextLayout;
      }
    },
    { immediate: true }
  );

  function addCard(typeId: string): string | null {
    con
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #764** (2026-12-24): **feat(BilibiliFetch): 指定时间点默认高清取帧，分离模型预览与图床原图**
  *Symptoms*: ## 问题  给 `snapshots` 指定秒数时，插件默认裁切 B 站进度条预览图。实测一段 1080P 视频只能拿到 480×270 的画面，模型读字幕和用户放大看图都会受影响。进度条预览还可能与指定时间的实际画面有偏差。  ## 改动  普通视频和番剧按时间点取帧时，保留 `hd_snapshot` 的两种显式用法，并把省略参数单独处理：  | `hd_snapshot` | 取图来源 | 模型附件 | 图床 | | --- | --- | --- | --- | | 省略 | 优先视频流，目标最高 1080P | 等比缩至长边最多 960 px，小图保留原样 | 原图 | | `true` | 优先视频流 | 原图，适合精读字幕或只支持附件的客户端 | 原图 | | `false` | 优先进度条预览，适合省流量 | 预览帧 | 预览帧 |  - 回执按实际附件顺序标注时间、原图和内联尺寸，继续沿用 #759 的相对图床路径。使用图床的客户端可以展示原图；直接引用内联附件时显示附件自身的尺寸。 - 明确指定时间点会增加流量和 FFmpeg 开销。先去重并按批量剩余图片名额取帧，失败的时间点尝试用进度条预览补齐，标注回退时间。缓存按 CID 和流尺寸区分。竖屏按短边选档。 - JEV 普通截图沿用自动模式，高清、原图、小字和省流量按需选择。同步结构化声明、工具提示和 README。全片分镜、区间、封面和课堂继续沿用各自取样策略。  ## 验证  - 插件及仓库 B 站相关 Python 测试共 230 项通过；`node --test tests/jevToolCallExp.test.js` 74 项通过。 - 本地合入后通过插件 stdio 对同一段视频取 4 个时间点：4 张图床原图均为 1920×1080，4 张内联附件均为 960×540。单独复测同一时间点，`true` 的附件与图床原图字节一致，`false` 取到 480×270 预览帧。 

- **Issue #763** (2026-12-24): **fix(bridge): 修复 Responses/Anthropic/Gemini 用户消息中的图片在协议转换时丢失**
  *Symptoms*: ## Problem  Images in user messages sent through `/v1/messages`, `/v1beta/models/*:generateContent` or `/v1/responses` never reach the model. The request returns 200, but the messages forwarded to `/v1/chat/completions` hold only the text. A message with only an image is dropped, and a request with nothing else returns 400.  ## Cause  The three extractors in `routes/protocolBridge.js` run the content through `normalizeTextContent`, which keeps text parts and skips everything else. `Plugin/VCPBridgeServer/bridgeserver.js` already forwards Responses `input_image`; the main route did not.  ## Fix  When a user message contains an image, its content is forwarded as an ordered array of `text` and `image_url` parts. Supported inputs:  - Responses: `input_image` (and `image_url`), with `detail` - Anthropic: `image` with a `base64` or `url` source - Gemini: `inlineData` / `inline_data` with an `image/*` type  Messages without images are still forwarded as a plain string, and assistant messages still carry only text. Images inside Anthropic `tool_result` blocks and Gemini audio or file data are not covered here.  ## Verification  A new test in `tests/protocolBridgeResponses.test.js` posts to the three routes and checks the forwarded messages. Its four cases fail on `main` and pass with the change.  `node --test tests/protocolBridgeResponses.test.js tests/vcpBridgeServerFc.test.js`: 26 pass, 0 fail (Node 22). Not tried against a real model provider. 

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

### Incident Patch 1: `74348220` (2026-12-23)
**Commit Message**: Merge pull request #760 from liukk222/fix/bilibilifetch-asr-cdn-timeouts

feat(BilibiliFetch): 支持自定义 ASR 超时与 CDN 节点选择并优化 DASH 拉音并发

**File**: `Plugin/BilibiliFetch/BilibiliFetch.py` (modified, +223/-35)
```diff
@@ -563,7 +563,8 @@ def extract_bvid(video_input: str) -> str | None:
 ASR_DEFAULT_MODEL = 'SenseVoiceSmall'
 ASR_CACHE_DIRNAME = '.asr_cache'
 ASR_TOTAL_BUDGET_SEC = 150.0
-ASR_DASH_PHASE_BUDGET_SEC = 6.0
+ASR_DOWNLOAD_TIMEOUT = 60.0
+ASR_DASH_PHASE_BUDGET_SEC = 25.0
 _ASR_TRACE = ContextVar('asr_trace', default=None)
 
 
@@ -591,12 +592,22 @@ def _asr_status():
 # pugv playurl 只接受 fnval=16（DASH）；fnval=1/0/platform=html5 实测均返回 -400 not dash，
 # 所以课堂不跑 durl 回退，只在 DASH 音频候选上做「海外节点 → 国内 UPOS 镜像」的 host 替换。
 CHEESE_DASH_PHASE_BUDGET_SEC = 20.0
-CHEESE_CDN_MIRROR_HOSTS = (
+# 默认国内 UPOS 镜像（优先较稳定的 08c / hw，再回退 cos / ali）
+ASR_CDN_DOMESTIC_HOSTS = (
+    'upos-sz-mirror08c.bilivideo.com',
+    'upos-sz-mirrorhw.bilivideo.com',
     'upos-sz-mirrorcos.bilivideo.com',
     'upos-sz-mirrorali.bilivideo.com',
-    'upos-sz-mirrorhw.bilivideo.com',
-    'upos-sz-mirror08c.bilivideo.com',
 )
+# 默认海外 CDN 镜像（优先 Akamai，再回退 aliov / hwov / cosov）
+ASR_CDN_OVERSEAS_HOSTS = (
+    'upos-hz-mirrorakam.akamaized.net',
+    'upos-sz-mirroraliov.bilivideo.com',
+    'upos-sz-mirrorhwov.bilivideo.com',
+    'upos-sz-mirrorcosov.bilivideo.com',
+)
+# 向后兼容旧常量名
+CHEESE_CDN_MIRROR_HOSTS = ASR_CDN_DOMESTIC_HOSTS
 # 超长课时保护：单次同步调用只有 60s，长音频下载+转码+上传+转写很容易撞线。
 # 超过该时长直接跳过单次 ASR 并给出人话提示，避免整单卡死。
 CHEESE_ASR_SINGLE_SHOT_MAX_SEC = 2100
@@ -610,6 +621,83 @@ def _asr_status():
 )
 
 
+_CDN_HOST_RE = re.compile(r'^[a-z0-9](?:[a-z0-9-]*[a-z0-9])?(?:\.[a-z0-9](?:[a-z0-9-]*[a-z0-9])?)+$')
+
+
+def _parse_positive_float(raw, default: float) -> tuple[float, bool]:
+    """解析正数秒值；空值或非法值回退默认值，并返回是否命中有效自定义值。"""
+    text = str(raw).strip() if raw is not None else ''
+    if not text:
+        return (default, False)
+    try:
+        value = float(text)
+    except (TypeError, ValueError):
+        return (default, False)
+    if not math.isfinite(value) or value <= 0:
+        return (default, False)
+    return (value, True)
+
+
+def _parse_bool_flag(raw, default: bool = False) -> bool:
+    text = str(raw).strip().lower() if raw is not None else ''
+    if text in ('true', '1', 'yes', 'on'):
+        return True
+    if text in ('false', '0', 'no', 'off'):
+        return False
+    return default
+
+
+def _parse_cdn_hosts(raw) -> list:
+    """解析逗号/分号/空白分隔的自定义 CDN 域名列表（支持带协议前缀，自动去重校验）。"""
+    text = str(raw).strip() if raw is not None else ''
+    if not text:
+        return []
+    hosts = []
+    for token in re.split(r'[,;\s]+', text):
+        item = token.strip()
+        if not item:
+            continue
+        if '://' in item:
+            try:
+                item = urllib.parse.urlsplit(item).hostname or ''
+            except Exception:
+                continue
+        else:
+            item = item.split('/', 1)[0].split(':', 1)[0]
+        host = item.strip().lower().rstrip('.')
+        if host and _CDN_HOST_RE.match(host) and host not in hosts:
+            hosts.append(host)
+    return hosts
+
+
+def _get_asr_timeouts() -> dict:
+    """读取可自定义的 ASR 各阶段超时预算（秒）。"""
+    dl_raw = get_config_priority('ASR_DOWNLOAD_TIMEOUT', ['ASR_DOWNLOAD_TIMEOUT'], '')
+    dash_raw = get_config_priority('ASR_DASH_PHASE_BUDGET_SEC', ['ASR_DASH_PHASE_BUDGET_SEC'], '')
+    tc_raw = get_config_priority('ASR_TRANSCODE_TIMEOUT', ['ASR_TRANSCODE_TIMEOUT', 'ASR_FFMPEG_TIMEOUT'], '')
+    req_raw = get_config_priority('ASR_REQUEST_TIMEOUT', ['ASR_REQUEST_TIMEOUT', 'ASR_API_TIMEOUT'], '')
+
+    download_t, has_dl = _parse_positive_float(dl_raw, ASR_DOWNLOAD_TIMEOUT)
+    dash_t, has_dash = _parse_positive_float(dash_raw, ASR_DASH_PHASE_BUDGET_SEC)
+    transcode_t, has_tc = _parse_positive_float(tc_raw, ASR_FFMPEG_TIMEOUT)
+    request_t, has_req = _parse_positive_float(req_raw, ASR_API_TIMEOUT)
+    return {
+        'download': download_t,
+        'dash': min(dash_t, download_t),
+        'transcode': transcode_t,
+        'request': request_t,
+        'has_custom_stage': has_dl or has_tc or has_req,
+        'has_custom_dash': has_dash,
+    }
+
+
+def _get_asr_cdn_config() -> tuple:
+    """读取自定义 CDN 节点与海外节点偏好设置。"""
+    custom_raw = get_config_priority('ASR_CDN_HOSTS', ['ASR_CDN_HOSTS'], '')
+    overseas_raw = get_config_priority('ASR_CDN_USE_OVERSEAS', ['ASR_CDN_USE_OVERSEAS'], 'false')
+    return (_parse_cdn_hosts(custom_raw), _parse_bool_flag(overseas_raw, default=False))
+
+
 def _get_asr_config() -> tuple:
     """读取 ASR 兜底配置：插件本地 config.env > 环境变量 > 全局 config.env > 默认值。"""
     api_url = (get_config_priority('ASR_API_URL', ['ASR_API_URL'], ASR_DEFAULT_API_URL) or '').strip()
@@ -821,12 +909,14 @@ def _asr_stream_urls(item: dict) -> list:
 
 
 def _cdn_mirror_urls(url: str) -> list:
-    """把海外 CDN 节点（cosov / akam）展开为「原节点 + 国内 UPOS 镜像」候选。
-
-    实测课堂 DASH 音频会落到 upos-sz-mirrorcosov.bilivideo.com（567）或
-    upos-hz-mirrorakam.akamaized.net（403）。B 站签名不绑定 host，保持路径与
-    签名 query 不变、只换 host 即可回退到 upos-sz-mirrorcos / ali /
```

**File**: `Plugin/BilibiliFetch/README.md` (modified, +7/-1)
```diff
@@ -68,9 +68,15 @@ HSV 环形色差 + 运动补偿 + 5 类跳变过滤 + 保序 DP 装箱 + 音频
 | `ASR_API_URL` | OpenAI 兼容 `/v1/audio/transcriptions` 地址 | `https://api.moark.com/v1/audio/transcriptions` |
 | `ASR_API_KEY` | Bearer 密钥；未配置时静默跳过 ASR 兜底 | 无 |
 | `ASR_MODEL` | 转写模型 | `SenseVoiceSmall` |
+| `ASR_DOWNLOAD_TIMEOUT` | 音频下载阶段总超时预算（秒） | `60` |
+| `ASR_DASH_PHASE_BUDGET_SEC` | DASH 纯音频下载阶段预算（秒） | `25` |
+| `ASR_TRANSCODE_TIMEOUT` | FFmpeg 转码超时（秒，兼容 `ASR_FFMPEG_TIMEOUT`） | `45` |
+| `ASR_REQUEST_TIMEOUT` | ASR 接口请求/响应超时（秒，兼容 `ASR_API_TIMEOUT`） | `90` |
+| `ASR_CDN_USE_OVERSEAS` | `ASR_CDN_HOSTS` 为空时是否优先使用海外默认 CDN 节点（`true`/`false`） | `false`（国内默认） |
+| `ASR_CDN_HOSTS` | 自定义 B 站 CDN 节点域名（逗号分隔）；为空时按 `ASR_CDN_USE_OVERSEAS` 选择国内/海外默认，非空时优先按顺序尝试并在失败时回退默认节点 | 空 |
 
 实现要点：
-- **拉音链路**：DASH 最低码率音频（含全部 `backupUrl`）优先；全部失败自动回退 `fnval=1, qn=16` 的 `durl` 低清流。CDN 下载仅带 `User-Agent`、`Referer: https://www.bilibili.com/`、`Accept: */*`，不带 Cookie / Origin；durl 回退流是音画合一的较大 MP4（样本约 26MB），超过 4MB 时额外用 `Range` 分片并发下载以压缩耗时（仍不携带 Cookie / Origin）。
+- **拉音链路**：DASH 最低码率音频（含全部 `backupUrl` + 镜像回退）优先，支持通过 1 字节 Range 探测获取大小并在 `>= 4MB` 时开启 Range 分片并发下载，同时对单候选设置超时上限避免单个慢节点耗尽预算；全部失败自动回退 `fnval=1, qn=16` 的 `durl` 低清流。CDN 下载仅带 `User-Agent`、`Referer: https://www.bilibili.com/`、`Accept: */*`，不带 Cookie / Origin。
 - **v2.7.0 转码与超时**：安装 `httpx>=0.27,<1`。宿主 180s，单次 ASR 预算 150s，下载截止于第 60s，转码截止于第 90s（FFmpeg 最多 45s，16kHz 单声道 32kbps MP3）。连接/写入/读取分别为 8/45/90s，另按剩余时间取消请求。失败回执附阶段和耗时，不自动重发；临时音频用后清理。
 - **文本与格式**：清洗 SenseVoice 控制标签与情绪/事件 emoji；回执来源标注 `【字幕来源：ASR语音转写（SenseVoiceSmall）】`；按字符数在视频时长内分配估算时间戳，兼容现有超长截断与 `sub_range` 续读。
 - **本地缓存**：按 `bvid+cid` 落盘到 `.asr_cache/<bvid>_<cid>.json`（目录已忽略），同一无字幕视频二次调用或续读直接命中，不重复拉流转写。
```

**File**: `Plugin/BilibiliFetch/config.env.example` (modified, +16/-0)
```diff
@@ -45,3 +45,19 @@ ASR_API_KEY=
 # 推荐 SenseVoiceSmall（长音频免切片，稳落 180s 同步超时内）
 ASR_MODEL=SenseVoiceSmall
 
+# --- ASR 超时预算与 CDN 节点自定义（可选）---
+# ASR_DOWNLOAD_TIMEOUT: 音频下载总超时预算（秒），默认 60
+# ASR_DASH_PHASE_BUDGET_SEC: DASH 纯音频下载阶段预算（秒），默认 25（避免过早回退大体积 durl）
+# ASR_TRANSCODE_TIMEOUT: FFmpeg 转码超时（秒），默认 45（兼容别名 ASR_FFMPEG_TIMEOUT）
+# ASR_REQUEST_TIMEOUT: ASR 接口上传/等待响应超时（秒），默认 90（兼容别名 ASR_API_TIMEOUT）
+ASR_DOWNLOAD_TIMEOUT=
+ASR_DASH_PHASE_BUDGET_SEC=
+ASR_TRANSCODE_TIMEOUT=
+ASR_REQUEST_TIMEOUT=
+
+# ASR_CDN_USE_OVERSEAS: 是否优先使用海外默认 CDN 节点（true / false，默认 false；仅在 ASR_CDN_HOSTS 为空时生效）
+ASR_CDN_USE_OVERSEAS=false
+# ASR_CDN_HOSTS: 自定义 B 站 CDN 节点域名（逗号分隔，留空时按 ASR_CDN_USE_OVERSEAS 选择国内默认或海外默认）
+# 示例：ASR_CDN_HOSTS=upos-sz-mirror08c.bilivideo.com,upos-sz-mirrorhw.bilivideo.com
+ASR_CDN_HOSTS=
+
```

**File**: `Plugin/BilibiliFetch/plugin-manifest.json` (modified, +7/-1)
```diff
@@ -19,7 +19,13 @@
     "USE_PUBLIC_URL": "string(可选)，是否使用公网地址返回图片/文件URL，true 使用 VarHttpsUrl（不带端口，适用于反代），false 使用 VarHttpUrl:端口（局域网），默认 false",
     "ASR_API_URL": "string(可选)，ASR 语音转写兜底接口地址（OpenAI 兼容 /v1/audio/transcriptions），默认 https://api.moark.com/v1/audio/transcriptions",
     "ASR_API_KEY": "string(可选)，ASR 接口 Bearer 密钥；未配置时静默跳过 ASR 兜底。仅写入插件目录 config.env（权限 600）或环境变量，绝不写入源码/日志/回执",
-    "ASR_MODEL": "string(可选)，ASR 模型名，默认 SenseVoiceSmall（长音频免切片，稳落 180s 同步超时内；不建议 whisper-large-v3-turbo / GLM-ASR）"
+    "ASR_MODEL": "string(可选)，ASR 模型名，默认 SenseVoiceSmall（长音频免切片，稳落 180s 同步超时内；不建议 whisper-large-v3-turbo / GLM-ASR）",
+    "ASR_DOWNLOAD_TIMEOUT": "string(可选)，ASR 音频下载阶段总超时预算（秒），默认 60",
+    "ASR_DASH_PHASE_BUDGET_SEC": "string(可选)，ASR DASH 纯音频下载阶段预算（秒），默认 25（避免过早放弃小体积 DASH 回退 durl）",
+    "ASR_TRANSCODE_TIMEOUT": "string(可选)，ASR FFmpeg 转码超时（秒），默认 45（兼容别名 ASR_FFMPEG_TIMEOUT）",
+    "ASR_REQUEST_TIMEOUT": "string(可选)，ASR 转写接口请求超时（秒），默认 90（兼容别名 ASR_API_TIMEOUT）",
+    "ASR_CDN_USE_OVERSEAS": "string(可选)，ASR_CDN_HOSTS 为空时是否优先使用海外默认 CDN 节点（true/false），默认 false（使用国内默认节点）",
+    "ASR_CDN_HOSTS": "string(可选)，自定义 B 站 CDN 节点域名（逗号分隔，如 upos-sz-mirror08c.bilivideo.com）；为空时按 ASR_CDN_USE_OVERSEAS 决定使用国内默认或海外默认"
   },
   "capabilities": {
     "invocationCommands": [
```

**File**: `Plugin/BilibiliFetch/tests/test_asr_fallback.py` (modified, +150/-0)
```diff
@@ -499,5 +499,155 @@ def fake_run(cmd, **kwargs):
         self.assertEqual(cmd[cmd.index('-b:a') + 1], '32k')
 
 
+class TestCustomTimeoutsAndCdnSelection(unittest.TestCase):
+    """自定义下载/转码/请求超时、海外节点开关、自定义节点与 DASH Range 并发。"""
+
+    def test_cdn_empty_custom_uses_domestic_default_when_overseas_false(self):
+        cfg = {'ASR_CDN_HOSTS': '', 'ASR_CDN_USE_OVERSEAS': 'false'}
+        url = 'https://upos-sz-mirrorcosov.bilivideo.com/upgcxcode/1/2/a.m4s?upsig=1'
+        with patch.object(bf, 'get_config_priority', side_effect=lambda k, env_keys=None, default='': cfg.get(k, default)):
+            hosts = [bf.urllib.parse.urlsplit(u).hostname for u in bf._cdn_mirror_urls(url)]
+        self.assertEqual(hosts[:4], list(bf.ASR_CDN_DOMESTIC_HOSTS))
+        self.assertEqual(hosts[-1], 'upos-sz-mirrorcosov.bilivideo.com')
+
+    def test_cdn_empty_custom_uses_overseas_default_when_overseas_true(self):
+        cfg = {'ASR_CDN_HOSTS': '', 'ASR_CDN_USE_OVERSEAS': 'true'}
+        url = 'https://upos-sz-mirrorcos.bilivideo.com/upgcxcode/1/2/a.m4s?upsig=1'
+        with patch.object(bf, 'get_config_priority', side_effect=lambda k, env_keys=None, default='': cfg.get(k, default)):
+            hosts = [bf.urllib.parse.urlsplit(u).hostname for u in bf._cdn_mirror_urls(url)]
+        self.assertEqual(hosts[:4], list(bf.ASR_CDN_OVERSEAS_HOSTS))
+        self.assertIn('upos-sz-mirrorcos.bilivideo.com', hosts)
+        for domestic in bf.ASR_CDN_DOMESTIC_HOSTS:
+            self.assertIn(domestic, hosts)
+
+    def test_cdn_custom_hosts_override_default_and_normalize_entries(self):
+        cfg = {
+            'ASR_CDN_HOSTS': 'https://upos-sz-mirrorhw.bilivideo.com/path, upos-sz-mirror08c.bilivideo.com, invalid host, upos-sz-mirrorhw.bilivideo.com',
+            'ASR_CDN_USE_OVERSEAS': 'true',
+        }
+        url = 'https://upos-sz-mirrorcosov.bilivideo.com/upgcxcode/1/2/a.m4s?upsig=1'
+        with patch.object(bf, 'get_config_priority', side_effect=lambda k, env_keys=None, default='': cfg.get(k, default)):
+            hosts = [bf.urllib.parse.urlsplit(u).hostname for u in bf._cdn_mirror_urls(url)]
+        self.assertEqual(hosts[:2], ['upos-sz-mirrorhw.bilivideo.com', 'upos-sz-mirror08c.bilivideo.com'])
+        self.assertEqual(len(hosts), len(set(hosts)))
+        self.assertIn('upos-hz-mirrorakam.akamaized.net', hosts)
+        self.assertIn('upos-sz-mirrorcosov.bilivideo.com', hosts)
+
+    def test_custom_timeouts_parsing_and_invalid_fallback(self):
+        cfg = {
+            'ASR_DOWNLOAD_TIMEOUT': '85',
+            'ASR_DASH_PHASE_BUDGET_SEC': '30',
+            'ASR_TRANSCODE_TIMEOUT': '60',
+            'ASR_REQUEST_TIMEOUT': '110',
+        }
+        with patch.object(bf, 'get_config_priority', side_effect=lambda k, env_keys=None, default='': cfg.get(k, default)):
+            t = bf._get_asr_timeouts()
+        self.assertEqual(t['download'], 85.0)
+        self.assertEqual(t['dash'], 30.0)
+        self.assertEqual(t['transcode'], 60.0)
+        self.assertEqual(t['request'], 110.0)
+        self.assertTrue(t['has_custom_stage'])
+        self.assertTrue(t['has_custom_dash'])
+
+        # 非法值回退默认值，且 dash 预算不超过 download 超时
+        bad_cfg = {
+            'ASR_DOWNLOAD_TIMEOUT': '15',
+            'ASR_DASH_PHASE_BUDGET_SEC': '99',
+            'ASR_TRANSCODE_TIMEOUT': '-5',
+            'ASR_REQUEST_TIMEOUT': 'abc',
+        }
+        with patch.object(bf, 'get_config_priority', side_effect=lambda k, env_keys=None, default='': bad_cfg.get(k, default)):
+            t2 = bf._get_asr_timeouts()
+        self.assertEqual(t2['download'], 15.0)
+        self.assertEqual(t2['dash'], 15.0)
+        self.assertEqual(t2['transcode'], bf.ASR_FFMPEG_TIMEOUT)
+        self.assertEqual(t2['request'], bf.ASR_API_TIMEOUT)
+
+    def test_transcribe_core_respects_custom_stage_timeouts(self):
+        cfg = {
+            'ASR_DOWNLOAD_TIMEOUT': '80',
+            'ASR_TRANSCODE_TIMEOUT': '55',
+            'ASR_REQUEST_TIMEOUT': '120',
+        }
+        captured = {}
+
+        def fake_fetch(work_dir, deadline):
+            captured['dl_budget'] = deadline - time.monotonic()
+            return [os.path.join(work_dir, 'a.bin')]
+
+        def fake_transcode(files, out_path, work_dir, deadline):
+            captured['tc_budget'] = deadline - time.monotonic()
+            with open(out_path, 'wb') as fh:
+                fh.write(b'ID3')
+            return True
+
+        def fake_request(mp3_path, api_url, api_key, model, deadline):
+            captured['req_budget'] = deadline - time.monotonic()
+            return 'hello world'
+
+        with tempfile.TemporaryDirectory() as td, \
+             patch.object(bf, '_asr_cache_dir', return_value=td), \
+             patch.object(bf, '_get_asr_config', return_value=_asr_config()), \
+             patch.object(bf, 'get_config_priority', side_effect=lambda k, env_keys=None, default='': cfg.get(k, default)), \
+             patch.object(bf, '_transcode_aud
```

**File**: `Plugin/BilibiliFetch/tests/test_cheese.py` (modified, +5/-5)
```diff
@@ -358,10 +358,10 @@ def test_cdn_mirror_candidates_for_overseas(self):
                '?e=1&upsig=abc&deadline=2')
         candidates = bf._cdn_mirror_urls(url)
         hosts = [urllib.parse.urlsplit(c).hostname for c in candidates]
-        self.assertEqual(hosts[0], 'upos-sz-mirrorcos.bilivideo.com')
-        self.assertIn('upos-sz-mirrorali.bilivideo.com', hosts)
+        self.assertEqual(hosts[0], 'upos-sz-mirror08c.bilivideo.com')
         self.assertIn('upos-sz-mirrorhw.bilivideo.com', hosts)
-        self.assertIn('upos-sz-mirror08c.bilivideo.com', hosts)
+        self.assertIn('upos-sz-mirrorcos.bilivideo.com', hosts)
+        self.assertIn('upos-sz-mirrorali.bilivideo.com', hosts)
         self.assertIn('upos-sz-mirrorcosov.bilivideo.com', hosts)
         for candidate in candidates:
             self.assertIn('upsig=abc', candidate)
@@ -370,7 +370,7 @@ def test_cdn_mirror_candidates_for_overseas(self):
     def test_cdn_mirror_candidates_for_akam_and_domestic(self):
         akam = 'https://upos-hz-mirrorakam.akamaized.net/a/b.m4s?upsig=1'
         hosts = [urllib.parse.urlsplit(c).hostname for c in bf._cdn_mirror_urls(akam)]
-        self.assertEqual(hosts[0], 'upos-sz-mirrorcos.bilivideo.com')
+        self.assertEqual(hosts[0], 'upos-sz-mirror08c.bilivideo.com')
         self.assertIn('upos-hz-mirrorakam.akamaized.net', hosts)
 
         domestic = 'https://upos-sz-mirrorcos.bilivideo.com/a/b.m4s?upsig=1'
@@ -391,7 +391,7 @@ def test_dash_candidates_lowest_with_all_backups_and_mirrors(self):
         ]}}
         candidates = bf._dash_audio_candidates(data)
         first_host = urllib.parse.urlsplit(candidates[0]).hostname
-        self.assertEqual(first_host, 'upos-sz-mirrorcos.bilivideo.com')
+        self.assertEqual(first_host, 'upos-sz-mirror08c.bilivideo.com')
         self.assertTrue(candidates[0].endswith('/lo.m4s'))
         self.assertTrue(any(c.endswith('/lo2.m4s') for c in candidates))
         self.assertTrue(any(c.endswith('/hi.m4s') for c in candidates))
```

---

### Incident Patch 2: `e2d5a9ce` (2026-12-24)
**Commit Message**: fix(bridge): 修复 Responses/Anthropic/Gemini 用户消息中的图片在协议转换时丢失 (#763)

Co-authored-by: Furkan Yıldız <[REDACTED_EMAIL]>

**File**: `routes/protocolBridge.js` (modified, +55/-5)
```diff
@@ -46,6 +46,56 @@ function normalizeTextContent(content, geminiParts = false) {
     return '';
 }
 
+/**
+ * 将各协议的图片块转换为内部统一的 image_url part；不是图片或缺少数据时返回 null
+ */
+function toImageUrlPart(item) {
+    if (!item || typeof item !== 'object') return null;
+
+    // OpenAI Responses input_image / Chat image_url
+    if (item.type === 'input_image' || item.type === 'image_url') {
+        const url = typeof item.image_url === 'string' ? item.image_url : item.image_url?.url;
+        const detail = item.image_url?.detail || item.detail;
+        return url ? { type: 'image_url', image_url: { url, ...(detail && { detail }) } } : null;
+    }
+
+    // Anthropic image（base64 / url）
+    if (item.type === 'image' && item.source) {
+        const { type, media_type: mediaType, data, url } = item.source;
+        if (type === 'base64' && mediaType && data) {
+            return { type: 'image_url', image_url: { url: `data:${mediaType};base64,${data}` } };
+        }
+        return type === 'url' && url ? { type: 'image_url', image_url: { url } } : null;
+    }
+
+    // Gemini inlineData（REST 同时接受 snake_case）
+    const inlineData = item.inlineData || item.inline_data;
+    const mimeType = inlineData?.mimeType || inlineData?.mime_type;
+    if (inlineData?.data && /^image\//i.test(mimeType || '')) {
+        return { type: 'image_url', image_url: { url: `data:${mimeType};base64,${inlineData.data}` } };
+    }
+
+    return null;
+}
+
+/**
+ * 提取消息正文：纯文本仍归一化为字符串；用户消息含图片时按原顺序保留为多模态 content 数组
+ */
+function normalizeMessageContent(role, content, geminiParts = false) {
+    if (role !== 'user' || !Array.isArray(content) || !content.some(toImageUrlPart)) {
+        return normalizeTextContent(content, geminiParts);
+    }
+
+    return content
+        .map(item => {
+            const imagePart = toImageUrlPart(item);
+            if (imagePart) return imagePart;
+            const text = normalizeTextContent([item], geminiParts);
+            return text ? { type: 'text', text } : null;
+        })
+        .filter(Boolean);
+}
+
 /**
  * 标准化消息角色
  */
@@ -523,7 +573,7 @@ function extractMessagesFromResponsesInput(input, instructions) {
         flushPendingFunctionCalls();
         flushPendingReasoning();
         const role = normalizeMessageRole(item.role || (item.type === 'message' ? 'user' : null));
-        const content = normalizeTextContent(item.content || item.output);
+        const content = normalizeMessageContent(role, item.content || item.output);
 
         if (role && content) {
             messages.push({ role, content });
@@ -583,7 +633,7 @@ function extractMessagesFromAnthropicBody(body) {
     if (Array.isArray(body.messages)) {
         for (const msg of body.messages) {
             const role = normalizeMessageRole(msg.role);
-            const content = normalizeTextContent(msg.content);
+            const content = normalizeMessageContent(role, msg.content);
             if (role && content) {
                 messages.push({ role, content });
             }
@@ -616,9 +666,9 @@ function extractMessagesFromGeminiBody(body) {
     if (Array.isArray(body.contents)) {
         for (const content of body.contents) {
             const role = content.role === 'model' ? 'assistant' : normalizeMessageRole(content.role || 'user');
-            const text = normalizeTextContent(content.parts, true);
-            if (role && text) {
-                messages.push({ role, content: text });
+            const messageContent = normalizeMessageContent(role, content.parts, true);
+            if (role && messageContent) {
+                messages.push({ role, content: messageContent });
             }
         }
     }
```

**File**: `tests/protocolBridgeResponses.test.js` (modified, +77/-0)
```diff
@@ -561,3 +561,80 @@ test('Gemini chat forwards standard text parts in turn order', async t => {
   ]);
   assert.equal(body.candidates[0].content.parts[0].text, 'ok');
 });
+
+test('user images reach chat completions from all three protocols', async t => {
+  let forwarded;
+  const app = createBridgeApp();
+  app.post('/v1/chat/completions', (req, res) => {
+    forwarded = req.body.messages;
+    res.json({ choices: [{ message: { content: 'ok' } }] });
+  });
+  const { server, port } = await listen(app);
+  const oldPort = process.env.PORT;
+  process.env.PORT = String(port);
+  t.after(async () => {
+    if (oldPort === undefined) delete process.env.PORT;
+    else process.env.PORT = oldPort;
+    await close(server);
+  });
+  const base = `http://127.0.0.1:${port}`;
+  const dataUrl = 'data:image/png;base64,iVBORw0KGgo=';
+  const image = { type: 'image_url', image_url: { url: dataUrl } };
+  const text = { type: 'text', text: 'What is this?' };
+
+  await t.test('Anthropic base64 and url sources', async () => {
+    const { response } = await requestJson(`${base}/v1/messages`, {
+      model: 'test',
+      max_tokens: 16,
+      messages: [
+        { role: 'user', content: [
+          { type: 'image', source: { type: 'base64', media_type: 'image/png', data: 'iVBORw0KGgo=' } },
+          { type: 'text', text: 'What is this?' }
+        ] },
+        { role: 'assistant', content: 'A cat.' },
+        { role: 'user', content: [{ type: 'image', source: { type: 'url', url: 'https://example.com/a.png' } }] }
+      ]
+    });
+    assert.equal(response.status, 200);
+    assert.deepEqual(forwarded, [
+      { role: 'user', content: [image, text] },
+      { role: 'assistant', content: 'A cat.' },
+      { role: 'user', content: [{ type: 'image_url', image_url: { url: 'https://example.com/a.png' } }] }
+    ]);
+  });
+
+  for (const inlineData of [
+    { inlineData: { mimeType: 'image/png', data: 'iVBORw0KGgo=' } },
+    { inline_data: { mime_type: 'image/png', data: 'iVBORw0KGgo=' } }
+  ]) {
+    await t.test(`Gemini ${Object.keys(inlineData)[0]}`, async () => {
+      const { response } = await requestJson(`${base}/v1beta/models/test:generateContent`, {
+        contents: [
+          { role: 'user', parts: [{ text: 'What is this?' }, inlineData] },
+          { role: 'model', parts: [{ text: 'A cat.' }, inlineData] }
+        ]
+      });
+      assert.equal(response.status, 200);
+      // chat completions 的 assistant 消息不接受图片，模型历史仍只转发文本
+      assert.deepEqual(forwarded, [
+        { role: 'user', content: [text, image] },
+        { role: 'assistant', content: 'A cat.' }
+      ]);
+    });
+  }
+
+  await t.test('Responses input_image', async () => {
+    const { response } = await requestJson(`${base}/v1/responses`, {
+      model: 'test',
+      input: [{ type: 'message', role: 'user', content: [
+        { type: 'input_text', text: 'What is this?' },
+        { type: 'input_image', image_url: dataUrl, detail: 'low' }
+      ] }]
+    });
+    assert.equal(response.status, 200);
+    assert.deepEqual(forwarded, [{
+      role: 'user',
+      content: [text, { type: 'image_url', image_url: { url: dataUrl, detail: 'low' } }]
+    }]);
+  });
+});
```

---

### Incident Patch 3: `8484bc25` (2026-12-23)
**Commit Message**: fix(GuanLan): eliminate backtest open-sizing look-ahead bias, enforce true dual-track slotting, and align docs (#762)

Co-authored-by: 冬竹子（翔） <[REDACTED_EMAIL]>

**File**: `Plugin/GuanLan/README.md` (modified, +34/-35)
```diff
@@ -276,7 +276,7 @@ K 线基于 TradingView Lightweight Charts 展示。实际可用指标和历史
 - 遵循 A 股红涨绿跌的颜色习惯；
 - 提供两类访问入口：
   1. **管理端入口（亦可在浏览器输入网址打开）**：启用插件后，在 VCPToolBox 管理端左侧栏点击「观澜 · A股智能投研平台」直达，或直接在浏览器访问下方本地网址；
-  2. **VCPChat 前端入口**：在 VCPChat「插件管理 → 应用功能（Feature）」中启用「观澜 · A股智能投研终端」，即可从右侧栏「应用」打开原生独立窗口。
+  2. **VCPChat 前端入口**：在 VCPChat「应用 → 插件 → 渲染层」中启用「观澜 · A股智能投研终端」，即可在右侧栏主页查看「观澜看盘」实时卡片，并从右侧栏「应用」打开原生独立窗口。
 
 默认访问地址：
 
@@ -1182,7 +1182,7 @@ GuanLan 是面向 [VCPToolBox](https://github.com/lioensky/VCPToolBox) 的混合
 - 可以访问所需行情及数据接口的网络环境；
 - 按需申请的 [Tushare](https://tushare.pro/) 数据接口凭据。
 
-终端支持从 VCPToolBox 管理端左侧栏（或浏览器输入本地网址）直接访问，也可配合 VCPChat 的「观澜终端」应用功能模块在右侧栏打开原生独立窗口。
+终端支持从 VCPToolBox 管理端左侧栏（或浏览器输入本地网址）直接访问，也可配合 VCPChat 的「观澜 · A股智能投研终端」渲染层插件在右侧栏打开原生独立窗口。
 
 ### 2. 放置插件目录
 
@@ -1672,7 +1672,7 @@ GuanLan 将这些思路转化为不同研究路径，而不是要求一只股票
 
 公开理论可以解释为什么值得研究某个变量，却很少能够直接回答应该使用60还是65。
 
-下面分两部分：先看 2026 年 12 月 22 日按现行信号规则补做的对照，再看 12 月 19 日的四组早期实验。两次研究使用同一段历史行情，但部分信号、弱市处理和退出规则不同。数字是机械策略的历史模拟结果，不是实盘业绩，也不是 AI 的投资回报。
+下面分两部分：先看按现行信号规则在 **2026 年 12 月 23 日**（消除开盘算仓前视偏差、修复 `T+0` 收盘退出延迟并落地 `3左+2右` 真独立分槽后）重跑的基线对照，再看四组参数敏感性对照实验。两次研究使用同一段历史行情，但部分信号、弱市处理和退出规则不同。数字是机械策略的历史模拟结果，不是实盘业绩，也不是 AI 的投资回报。
 
 #### 实验条件
 
@@ -1688,19 +1688,19 @@ GuanLan 将这些思路转化为不同研究路径，而不是要求一只股票
 
 | 研究组合 | 弱市处理 | 累计收益 | 最大回撤 | 平仓记录数 |
 |---|---|---:|---:|---:|
-| 旧简化超跌信号 | 满足三项证明才放行 | +35.96% | 23.83% | 162 |
-| 旧简化超跌信号 | 不按市场状态拦截 | +23.43% | 36.58% | 213 |
-| 现行短期超跌反弹信号 | 不按市场状态拦截 | +41.03% | 18.98% | 150 |
-| 趋势信号，RSI6 ≤ 60 | 空头期暂停新增趋势仓位 | +44.43% | 44.07% | 297 |
-| 趋势与短期超跌组合 | 空头期停开趋势仓，保留超跌研究 | +44.10% | 33.94% | 328 |
+| 旧简化超跌信号 | 满足三项证明才放行 | +35.45% | 23.47% | 162 |
+| 旧简化超跌信号 | 不按市场状态拦截 | +22.14% | 36.41% | 213 |
+| 现行短期超跌反弹信号 | 不按市场状态拦截 | **+40.28%** | **19.06%** | 150 |
+| 趋势信号，RSI6 ≤ 60 | 空头期暂停新增趋势仓位 | +14.80% | 38.68% | 307 |
+| 趋势与短期超跌组合（`3左+2右` 独立分槽） | 空头期停开趋势仓，保留超跌研究 | **+40.21%** | 29.29% | 229 |
 
-**哪两行适合比较信号改动？** 第二行和第三行的弱市处理与退出设置相同。在这个区间内，更换超跌信号规则后，累计收益提高 17.60 个百分点，最大回撤减少 17.60 个百分点。第一行的 +35.96% 还采用了不同的弱市规则，不能用它与 +41.03% 的差值衡量信号改动。
+**哪两行适合比较信号改动？** 第二行和第三行的弱市处理与退出设置相同。在这个区间内，更换超跌信号规则后，累计收益提高 18.14 个百分点，最大回撤减少 17.35 个百分点。第一行的 +35.45% 还采用了不同的弱市规则，不能用它与 +40.28% 的差值衡量信号改动。
 
-**为什么还要看回撤？** 最后两行的累计收益只差 0.33 个百分点，双轨组合的最大回撤却低了 10.13 个百分点。即便如此，33.94% 的历史回撤仍然很大。不同组合的交易频率和资金占用也不同。
+**为什么还要看回撤？** 第三行的单独现行超跌收益最高（+40.28%），最大回撤仅 19.06%，风险收益比最优；第五行的双轨真分槽（3 左 + 2 右）相比纯趋势组合收益高出 25.41 个百分点、最大回撤低 9.39 个百分点（2026 年微亏 -2.66%，不再表述为“三年全正”）。即便如此，29.29% 的历史回撤仍然不低。
 
-「优质企业错杀」另有一组简化试验：仅使用估值分位和回调等代理条件，累计收益 +5.44%，最大回撤 26.88%。历史时点的 ROE 和现金流检查未完整接入，不能把它当成该路径完整复筛的成绩。
+「优质企业错杀」另有一组简化试验：仅使用估值分位和回调等代理条件，全期不拦空头时累计收益 -11.89%（最大回撤 42.60%），在三项证明拦截下为 +40.47%（最大回撤 23.43%），两者反差达 52 个百分点。由于历史时点的 ROE 和现金流检查未完整接入，不能把它当成该路径完整复筛的成绩。
 
-**资料与复现范围**：终端「三年实证与红线」读取随包的[早期实验摘要](./docs/ablation_summary_v1.json)，其中的旧版超跌结果为 +35.96%。上表补充了 12 月 22 日的复测记录，未替换终端数据。可查看[研究脚本](./gl_ablation_research.py)中的策略组合。安装包不含完整的历史 SQLite 数据库或内部研究报告，打开看板并不等于在本机重新完成回测。
+**资料与复现范围**：终端「三年实证与红线」读取随包的[实验摘要](./docs/ablation_summary_v1.json)，已与上表同步为 2026-12-23 消除前视偏差后的同一批校准数据。可查看[研究脚本](./gl_ablation_research.py)中的策略组合与回测实现。安装包不含完整的历史 SQLite 数据库或内部研究报告，打开看板并不等于在本机重新完成回测。
 
 #### 早期参数对照实验
 
@@ -1713,15 +1713,15 @@ GuanLan 将这些思路转化为不同研究路径，而不是要求一只股票
 
 | RSI6 上限 | 全期累计收益 | 2024年窗口 | 2025年窗口 | 2026年窗口 |
 |---|---:|---:|---:|---:|
-| **60** | **-13.21%** | +13.26% | +4.92% | -18.05% |
-| 65 | -36.18% | -10.26% | +10.54% | -43.59% |
-| 70 | -89.52% | -43.79% | -64.54% | -48.84% |
-| 75 | -88.33% | -46.50% | -54.95% | -57.96% |
-| 不限制 | -92.52% | -53.10% | -70.21% | -48.38% |
+| **60** | **-43.17%** | +17.14% | -26.44% | -23.18% |
+| 65 | -53.49% | -11.78% | -30.07% | -45.65% |
+| 70 | -85.21% | -32.49% | -59.07% | -32.04% |
+| 75 | -88.10% | -40.09% | -59.53% | -64.62% |
+| 不限制 | -90.02% | -48.08% | -74.48% | -51.66% |
 
 表内数值为不同模拟实验的区间累计收益，各年度窗口单独评价，不应直接相加或连乘还原全期结果。
 
-在这组实验中，上限60相对于65的全期表现改善了22.97个百分点；但2025年窗口中65表现更好，而且60对应的全期最大回撤约51.5%，高于65对应的约48.2%。
+在这组实验中，上限60相对于65的全期表现改善了10.32个百分点，且在2024、2025、2026三个年度分窗均优于65；但60对应的全期最大回撤约63.0%，略高于65对应的约59.5%。本表属跨年度分窗敏感性观察，而非严格“训练窗寻优→冻结→未来测试窗”的滚动样本外验证。
 
 因此，这项调整的理由是减少对短期过热趋势的暴露，而不是宣称60是所有时期的最优参数。
 
@@ -1736,11 +1736,11 @@ GuanLan 将这些思路转化为不同研究路径，而不是要求一只股票
 
 | 空头环境处理方式 | 全期累计收益 | 最大回撤 | 平仓记录数 |
 |---|---:|---:|---:|
-| 不限制新增仓位 | -73.04% | 75.81% | 446 |
-| 板块、个股、资金三项条件同时满足才放行 | -36.18% | 48.18% | 412 |
-| **暂停新增趋势仓位** | **-15.72%** | 56.03% | 349 |
+| 不限制新增仓位 | -57.14% | 66.57% | 462 |
+| 板块、个股、资金三项条件同时满足才放行 | -53.49% | 59.47% | 420 |
+| **暂停新增趋势仓位** | **-19.62%** | **49.62%** | 360 |
 
-在这一研究设置下，三项条件组合比完全不限制表现更好，但其累计收益仍低于暂停新增趋势仓位。另一方面，三项条件组合的最大回撤低于暂停新增仓位，因此不能说某一种处理方式在所有指标上都占优。
+在这一研究设置下，100 次等量随机对照均值为 -53.03%，三项条件同时满足（-53.49%）仅位于第 53 百分位，未显示超越随机的显著增量；而**暂停新增趋势仓位（-19.62%，最大回撤 49.62%）在收益与回撤上均大幅占优**。
 
 这也是默认趋势研究在空头环境中采取保守处理，同时仍保留个股独立强度和资金研究能力的原因。
 
@@ -1753,16 +1753,15 @@ GuanLan 将这些思路转化为不同研究路径，而不是要求一只股票
 
 在相同研究框架中，对不同退出方法进行比较：
 
-| 退出方法 | 胜率 | 全期累计收益 | 最大回撤 |
-|---|---:|---:|---:|
-| 固定目标退出 | 33.25% | -36.18% | 48.18% |
-| 拥挤时分批减仓 | 50.19% | -55.51% | 62.86% |
-
-分批减仓的胜率提高了16.94个百分点，但累计收益下降了19.33个百分点。
+| 退出方法 
```

**File**: `Plugin/GuanLan/docs/ablation_summary_v1.json` (modified, +64/-51)
```diff
@@ -1,5 +1,7 @@
 {
-  "schema_version": "1.0",
+  "schema_version": "1.1",
+  "calibrated_at": "2026-12-23",
+  "calibration_id": "2026-12-23-causality-t1-slots",
   "source_report": "docs/cross_cycle_ablation_report_20261219.md",
   "archive": {
     "daily_days": 718,
@@ -11,100 +13,111 @@
     "eval_days": 660,
     "hs300_eval_return_pct": 10.99,
     "simulation_groups": "150+",
-    "runtime_sec": 146.53
+    "runtime_sec": 229.33
   },
   "constitution": [
     {
       "id": "R1",
       "title": "趋势防追高硬红线：RSI6 ≤ 60",
       "status": "已上线",
-      "metric": "全期少亏 +22.97pp",
-      "detail": "RSI6 放宽至 70 以上三折全线崩盘（-44%～-70%/年）；收紧至 60 在 2024 (+13.26%) 与 2026 (-18.05%) 大幅跑赢旧线 65。"
+      "metric": "全期少亏 +10.32pp（三年分窗全优）",
+      "detail": "RSI6 放宽至 70 以上全期崩盘（-85.21%～-90.02%）；收紧至 60（-43.17%）在 2024 (+17.14%)、2025 (-26.44%) 与 2026 (-23.18%) 三个独立窗口全数跑赢旧线 65（-53.49%）。"
     },
     {
       "id": "R2",
-      "title": "左侧双轨升为主轨（分槽不互挤）",
+      "title": "左侧双轨升为主轨（3左+2右真分槽不互挤）",
       "status": "已上线",
-      "metric": "oversold +35.96% (超额+24.97pp)",
-      "detail": "三年牛熊中左侧均值回归全面领先右侧追突破（trend -36.18%），回撤与手续费拖累均仅约趋势轨一半。"
+      "metric": "oversold_prod +40.28% (回撤19.06%)",
+      "detail": "现行 5 门短期超跌内核全期 +40.28%（PF 1.29，费率 3.79%）；与趋势轨（RSI≤60 + stop_new）按 3 左 + 2 右独立分槽合成 dual_prod 得 +40.21%（回撤 29.29%，PF 1.14，费率 5.62%）。"
     },
     {
       "id": "R3",
       "title": "空头期趋势突破轨默认严停新仓",
       "status": "已上线",
-      "metric": "stop_new -15.72% vs 豁免 -36.18%",
-      "detail": "三证明豁免虽跑赢等量随机 P80（+9.89pp），但在空头期仍明显逊于严停新仓（差距 20.46pp）；机会研究转向左侧双轨。"
+      "metric": "stop_new -19.62% vs 三证明 -53.49% (+33.87pp)",
+      "detail": "消除前视与退出延迟后，三证明在 100 次等量随机对照中仅处 P53（随机均值 -53.03%，无显著增量）；空头严停新仓（-19.62%，回撤 49.62%）大幅占优。"
     },
     {
       "id": "R4",
-      "title": "维持固定目标 · 冻结 C 线动态追踪大改",
+      "title": "冻结 C 线 ATR 吊灯大改 · 拥挤复核保持只读",
       "status": "保持冻结",
-      "metric": "fixed_15 -36.18% vs 吊灯 -69%～-72%",
-      "detail": "RSI≥70 减半制造“胜率幻觉”（50.19% 胜率却亏 -55.51%），吊灯与 MA20 破位在高震荡 A 股中显著劣化。"
+      "metric": "3ATR吊灯 -57.17%～-70.74% / 拥挤减半 -15.75%",
+      "detail": "ATR 吊灯（-57.17%～-74.61%；RSI≤60+stop_new 下 3ATR 为 -70.74%）与 MA20 破位（-84.63%）显著劣化。修复 T+0 收盘退出延迟后，过热 RSI≤65 趋势流上的 RSI≥70 减半实为 -15.75%（撤回旧版因延迟 Bug 产生的“-55.51% 胜率幻觉”表述），但其换手费率达 8.73% 且仍为负收益，target_crowding_review 继续保持只读复核定位。"
     },
     {
       "id": "R5",
       "title": "小资金严控换手（5 元最低佣金摩擦）",
       "status": "已执行",
-      "metric": "2万高频拖累 18.98%",
-      "detail": "2 万本金跑高频趋势三年被最低佣金吃掉 18.98% 并跳过 449 次信号；优先低换手左侧策略（费率 3.50%–3.88%）。"
+      "metric": "2万高频拖累 21.05%",
+      "detail": "2 万本金跑高频趋势三年被最低佣金吃掉 21.05% 并跳过 304 次信号；优先低换手左侧策略（费率 3.79%）。"
     }
   ],
   "ablation": {
     "c1_bear_gate": {
-      "mc_random_mean_pct": -46.07,
-      "mc_random_p5_pct": -66.84,
-      "mc_random_p95_pct": -20.92,
-      "proof_all_3_pctile": 80,
+      "mc_random_mean_pct": -53.03,
+      "mc_random_p5_pct": -74.02,
+      "mc_random_p95_pct": -26.76,
+      "proof_all_3_pctile": 53,
       "rows": [
-        { "key": "stop_new", "label": "严停新仓", "return_pct": -15.72, "max_dd_pct": 56.03, "win_rate_pct": 33.52, "profit_factor": 0.97, "fee_pct": 7.32 },
-        { "key": "proof_moneyflow", "label": "仅资金流", "return_pct": -34.73, "max_dd_pct": 48.67, "win_rate_pct": 34.11, "profit_factor": 0.92, "fee_pct": 7.77 },
-        { "key": "proof_all_3", "label": "现行三证明", "return_pct": -36.18, "max_dd_pct": 48.18, "win_rate_pct": 33.25, "profit_factor": 0.92, "fee_pct": 7.69 },
-        { "key": "proof_sector", "label": "仅板块", "return_pct": -45.88, "max_dd_pct": 53.12, "win_rate_pct": 32.46, "profit_factor": 0.90, "fee_pct": 7.51 },
-        { "key": "proof_sector_flow", "label": "板块+资金流", "return_pct": -48.42, "max_dd_pct": 53.70, "win_rate_pct": 32.84, "profit_factor": 0.88, "fee_pct": 7.15 },
-        { "key": "proof_rs20_ma", "label": "仅RS20均线", "return_pct": -73.04, "max_dd_pct": 75.81, "win_rate_pct": 30.72, "profit_factor": 0.80, "fee_pct": 7.04 },
-        { "key": "none", "label": "不拦截", "return_pct": -73.04, "max_dd_pct": 75.81, "win_rate_pct": 30.72, "profit_factor": 0.80, "fee_pct": 7.04 }
+        { "key": "stop_new", "label": "严停新仓", "return_pct": -19.62, "max_dd_pct": 49.62, "win_rate_pct": 33.06, "profit_factor": 0.96, "fee_pct": 7.46 },
+        { "key": "proof_sector", "label": "仅板块", "return_pct": -47.54, "max_dd_pct": 59.18, "win_rate_pct": 33.18, "profit_factor": 0.91, "fee_pct": 8.28 },
+        { "key": "proof_sector_flow", "label": "板块+资金流", "return_pct": -53.27, "max_dd_pct": 58.77, "win_rate_pct": 32.22, "profit_factor": 0.87, "fee_pct": 7.17 },
+        { "key": "proof_all_3", "label": "现行三证明", "return_pct": -53.49, "max_dd_pct": 59.47, "win_rate_pct": 32.38, "profit_factor": 0.87, "fee_pct": 7.23 },
+        { "key": "proof_moneyflow", "label": "仅资金流", "return_pct": -55.09, "max_dd_pct": 62.20, "win_rate_pct": 32.13, "profit_factor": 0.85, "fee_pct": 7.30 },
+        { "key": "proof_rs20_ma", "label": "仅RS20均线", "return_pct": -57.14, "max_dd_pct": 6
```

**File**: `Plugin/GuanLan/gl_ablation_research.py` (modified, +178/-73)
```diff
@@ -9,7 +9,7 @@
 - C3 (GL-DEC-X03): Paired exit comparison on identical entry stream (6 exits).
 - C4 (GL-DEC-X04): 5-tier capital scaling (20k / 50k / 100k / 500k / 2M).
 - C5 (Cross-Year Sensitivity Sweep): RSI6 upper-cap sweep (60/65/70/75/None) across 2024/2025/2026.
-- C6 (Batch 14 Production Baseline): Unified `gl_signal_kernel` left-side gates vs legacy simplified prototype.
+- C6 (Batch 14 Production Baseline): Unified `gl_signal_kernel` left-side gates vs legacy simplified prototype; open-price sizing, T+0 close exit signals & true dual_prod slots (2026-12-23).
 """
 from __future__ import annotations
 
@@ -80,6 +80,7 @@ class Position:
     target_price: float
     highest_price: float
     partial_sold: bool = False
+    track: str = "trend"
 
 
 @dataclass
@@ -89,6 +90,22 @@ class Order:
     reason: str
     score: float = 0.0
     sell_fraction: float = 1.0
+    track: str = "trend"
+
+
+def _open_mark_price(
+    code: str,
+    pos: Position,
+    day_bars: dict[str, tuple],
+    last_raw: dict[str, float],
+) -> float:
+    """Price known at market open (never intraday high/low/close)."""
+    bar = day_bars.get(code)
+    if bar is not None and bar[5] > 0:
+        return bar[0]
+    if bar is not None and bar[4] > 0:
+        return bar[4]
+    return last_raw.get(code, pos.raw_cost)
 
 
 def precompute_3y_features(
@@ -413,18 +430,28 @@ def simulate(
     stop_pct: float = DEFAULT_STOP_PCT,
     random_seed: int = 20261219,
     random_pass_rate: float = 0.0,
+    left_max_slots: int | None = None,
+    trend_max_slots: int | None = None,
+    include_trades: bool = False,
 ) -> dict:
     """Fast event-driven simulation consuming precomputed 3-year features."""
     days = bundle["days"]
     bars_all = bundle["bars_by_day"]
     by_day = pre["by_day"]
     rng = random.Random(random_seed) if bear_policy == "random_matched" else None
+    is_slotted = strategy_mode == "dual_prod"
+    if is_slotted:
+        l_cap = left_max_slots if left_max_slots is not None else (max_positions + 1) // 2
+        t_cap = trend_max_slots if trend_max_slots is not None else max(0, max_positions - l_cap)
+    else:
+        l_cap = t_cap = max_positions
 
     cash = float(initial_capital)
     positions: dict[str, Position] = {}
     pending: list[Order] = []
     last_raw: dict[str, float] = {}
     closed: list[dict] = []
+    fills: list[dict] = []
     eq_curve: list[float] = []
     hs_start = hs_end = None
 
@@ -459,7 +486,22 @@ def simulate(
                 hs_start = hsc
             hs_end = hsc
 
-        already_adj = set()
+        # Step 0: Apply overnight ex-right adjustments before open valuation or order execution
+        for code, pos in positions.items():
+            if pos.entry_day >= day:
+                continue
+            bar = day_bars.get(code)
+            if bar is None or bar[5] <= 0:
+                continue
+            ratio = pday["ex_open"].get(code, 1.0)
+            if ratio != 1.0:
+                pos.shares /= ratio
+                pos.raw_cost *= ratio
+                pos.stop_price *= ratio
+                pos.target_price *= ratio
+                pos.highest_price *= ratio
+                stats["ex_right_adj"] += 1
+
         next_pending: list[Order] = []
 
         # Execute pending sells & buys at open
@@ -479,15 +521,6 @@ def simulate(
                 next_pending.append(o)
                 continue
             op, _h, _l, _c, pre_c, _v, _a = bar
-            ratio = pday["ex_open"].get(o.ts_code, 1.0)
-            if ratio != 1.0:
-                pos.shares /= ratio
-                pos.raw_cost *= ratio
-                pos.stop_price *= ratio
-                pos.target_price *= ratio
-                pos.highest_price *= ratio
-                stats["ex_right_adj"] += 1
-            already_adj.add(o.ts_code)
             ld = round(pre_c * (1.0 - board_limit_pct(o.ts_code)), 2)
             if op <= ld + 0.005:
                 stats["deferred_limit_down"] += 1
@@ -509,17 +542,50 @@ def simulate(
             alloc_fee = pos.entry_fee * (s_qty / pos.shares)
             cost = s_qty * pos.raw_cost + alloc_fee
             pnl = (gross - fee) - cost
-            closed.append({"pnl": pnl, "hold": idx - pos.entry_idx, "reason": o.reason})
+            closed.append({
+                "ts_code": o.ts_code,
+                "entry_day": pos.entry_day,
+                "exit_day": day,
+                "shares": s_qty,
+                "price": op,
+                "pnl": pnl,
+                "hold": idx - pos.entry_idx,
+                "reason": o.reason,
+                "track": pos.track,
+            })
+            if include_trades:
+                fills.append({
+                    "side": "sell",
+                    "day": day,
+                    "ts_code": o.ts_code,
+                    "shares": s_qty,
+                    "price": op,
+                    "fee": fee,
+                    "reason": o.reason,
+                
```

**File**: `Plugin/GuanLan/gl_event_backtest.py` (modified, +154/-65)
```diff
@@ -1,4 +1,4 @@
-"""Pure-local event-driven A-share backtester (GuanLan v3.0 Phases 03-06).
+"""Pure-local event-driven A-share backtester (GuanLan v3.0 Phases 03-06; causality/T+1/dual_slotted calibrated 2026-12-23).
 
 Zero network access. Reads local `market_data/` daily snapshots via `kline_archive`,
 `daily_basic_*.json`, `hs300_daily_cache.json`, and `sw2021_members_cache.json`.
@@ -430,6 +430,21 @@ def precompute_daily_signals(
     }
 
 
+def _open_mark_price(
+    code: str,
+    pos: Position,
+    day_bars: dict[str, tuple],
+    last_raw_close: dict[str, float],
+) -> float:
+    """Return price known at market open (never intraday high/low/close)."""
+    bar = day_bars.get(code)
+    if bar is not None and bar[5] > 0:
+        return bar[0]
+    if bar is not None and bar[4] > 0:
+        return bar[4]
+    return last_raw_close.get(code, pos.raw_cost)
+
+
 def run_backtest(
     bundle: MarketBundle,
     *,
@@ -444,11 +459,19 @@ def run_backtest(
     min_mv_wan: float = 300000.0,
     min_avg_amount_k: float = 50000.0,
     precomputed: dict | None = None,
+    left_max_slots: int | None = None,
+    trend_max_slots: int | None = None,
 ) -> dict:
     """Run deterministic event-driven backtest over local MarketBundle."""
     cash = float(initial_capital)
     positions: dict[str, Position] = {}
     pending_orders: list[PendingOrder] = []
+    is_slotted = strategy_mode == "dual_slotted"
+    if is_slotted:
+        l_cap = left_max_slots if left_max_slots is not None else (max_positions + 1) // 2
+        t_cap = trend_max_slots if trend_max_slots is not None else max(0, max_positions - l_cap)
+    else:
+        l_cap = t_cap = max_positions
 
     use_pre = (
         precomputed is not None
@@ -501,9 +524,30 @@ def run_backtest(
             continue
         pday = precomputed["by_day"][day] if use_pre else None
 
+        # Step 0: Apply overnight ex-right adjustments before open valuation or order execution.
+        # Do NOT mutate last_raw_close here so use_pre=False Step C keeps its prior-close baseline.
+        if in_window and positions:
+            for code, pos in positions.items():
+                if pos.entry_day >= day:
+                    continue
+                bar = day_bars.get(code)
+                if bar is None or bar[5] <= 0:
+                    continue
+                ratio = (
+                    pday["ex_ratios_open"].get(code, 1.0)
+                    if use_pre
+                    else _compute_ex_ratio(last_raw_close.get(code), bar[4])
+                )
+                if ratio != 1.0:
+                    pos.shares /= ratio
+                    pos.raw_cost *= ratio
+                    pos.stop_price *= ratio
+                    pos.target_price *= ratio
+                    pos.highest_price *= ratio
+                    stats["ex_right_adjustments"] += 1
+
         # Step A: Execute pending orders from previous day's close at today's open
         next_pending: list[PendingOrder] = []
-        already_adjusted: set[str] = set()
         if in_window and pending_orders:
             # Sells first so freed cash can fund buys only on subsequent days (conservative)
             sells = [o for o in pending_orders if o.side == "sell"]
@@ -523,20 +567,6 @@ def run_backtest(
                     next_pending.append(order)
                     continue
                 op, _h, _l, _c, pre_c, _vol, _amt = bar
-                # Apply ex-right ratio before checking limit-down & executing
-                ratio = (
-                    pday["ex_ratios_open"].get(order.ts_code, 1.0)
-                    if use_pre
-                    else _compute_ex_ratio(last_raw_close.get(order.ts_code), pre_c)
-                )
-                if ratio != 1.0:
-                    pos.shares /= ratio
-                    pos.raw_cost *= ratio
-                    pos.stop_price *= ratio
-                    pos.target_price *= ratio
-                    pos.highest_price *= ratio
-                    stats["ex_right_adjustments"] += 1
-                already_adjusted.add(order.ts_code)
                 lim_pct = board_limit_pct(order.ts_code)
                 limit_down = round(pre_c * (1.0 - lim_pct), 2)
                 if op <= limit_down + 0.005:
@@ -578,13 +608,27 @@ def run_backtest(
                     pos.entry_fee -= alloc_entry_fee
                     pos.partial_sold = True
 
+            # Lock open-time equity & per-slot budget once across all buys in the same batch
+            eq_open = cash + sum(
+                p.shares * _open_mark_price(c, p, day_bars, last_raw_close)
+                for c, p in positions.items()
+            )
+            slot_budget = eq_open / max_positions if max_positions > 0 else 0.0
+
             # Execute buys
             for order in buys:
                 if order.ts_code in positions:
                     continue
                 if len(positions) >= max_positions:
                     stats["skipped_max
```

**File**: `Plugin/GuanLan/gl_left_pool.py` (modified, +2/-2)
```diff
@@ -159,7 +159,7 @@ def _compute_sqlite_percentiles(
         return {}
     pe_hist: dict[str, list[float]] = {c: [] for c in target_codes}
     pb_hist: dict[str, list[float]] = {c: [] for c in target_codes}
-    uri = f"file:{sqlite_path.as_posix()}?mode=ro"
+    uri = f"{sqlite_path.resolve().as_uri()}?mode=ro" # percent-encoded URI
     con = None
     try:
         con = sqlite3.connect(uri, uri=True, timeout=5.0)
@@ -268,7 +268,7 @@ def build_left_pool(
     if sq_path.is_file():
         con = None
         try:
-            con = sqlite3.connect(f"file:{sq_path.as_posix()}?mode=ro", uri=True, timeout=5.0)
+            con = sqlite3.connect(f"{sq_path.resolve().as_uri()}?mode=ro", uri=True, timeout=5.0)
             for ts, pe_ttm, pb in con.execute(
                 "SELECT ts_code, pe_ttm, pb FROM daily_basic WHERE trade_date = ?", (d,)
             ):
```

**File**: `Plugin/GuanLan/risk_config.json` (modified, +2/-2)
```diff
@@ -1,6 +1,6 @@
 {
-  "_meta": "GuanLan v5.0.0 risk stack config | OVERRIDE layer only - code-embedded defaults are the floor, this file tunes them; if missing/corrupt, gates fall back to embedded defaults. Semantics: single_trade_risk = (entry - stop_loss) * shares vs pct of total_capital; daily circuit breaker measured on realized losses vs day-open total_capital; consecutive_loss counts STOP-LOSS exits (closed trades with negative pnl), floating drawdown does not count; HONORED KEYS: single_trade_risk_pct, daily_circuit_breaker_pct, consecutive_loss_halt, min_lot_threshold, bear_policy. Provenance: single_trade_risk_pct 2% <- Van Tharp (1998) / Larry Hite (1989); daily_circuit_breaker_pct 3% <- prop-trading conservative lower bound (3-5%); consecutive_loss_halt 3 <- Barber & Odean (2000) empirical threshold; bear_policy=stop_new <- 2024-2026 cross-cycle ablation (stop_new -15.72% vs proof_all_3 -36.18%). Value clamping enforced in code (pct hard cap 10%).",
-  "_bear_policy_provenance": "2024-2026 cross-cycle empirical baseline (stop_new -15.72% vs proof_all_3 -36.18%); single authoritative config source; allowed values: stop_new | proof_all_3",
+  "_meta": "GuanLan v5.0.0 risk stack config | OVERRIDE layer only - code-embedded defaults are the floor, this file tunes them; if missing/corrupt, gates fall back to embedded defaults. Semantics: single_trade_risk = (entry - stop_loss) * shares vs pct of total_capital; daily circuit breaker measured on realized losses vs day-open total_capital; consecutive_loss counts STOP-LOSS exits (closed trades with negative pnl), floating drawdown does not count; HONORED KEYS: single_trade_risk_pct, daily_circuit_breaker_pct, consecutive_loss_halt, min_lot_threshold, bear_policy. Provenance: single_trade_risk_pct 2% <- Van Tharp (1998) / Larry Hite (1989); daily_circuit_breaker_pct 3% <- prop-trading conservative lower bound (3-5%); consecutive_loss_halt 3 <- Barber & Odean (2000) empirical threshold; bear_policy=stop_new <- 2024-2026 cross-cycle ablation (stop_new -19.62% vs proof_all_3 -53.49%, 2026-12-23 look-ahead-free calibration). Value clamping enforced in code (pct hard cap 10%).",
+  "_bear_policy_provenance": "2024-2026 cross-cycle empirical baseline (stop_new -19.62% vs proof_all_3 -53.49%, random-matched P53, 2026-12-23 look-ahead-free calibration); single authoritative config source; allowed values: stop_new | proof_all_3",
   "single_trade_risk_pct": 0.02,
   "daily_circuit_breaker_pct": 0.03,
   "consecutive_loss_halt": 3,
```

#### Recent Merged Pull Requests:
- **PR #764** (2026-12-24): feat(BilibiliFetch): 指定时间点默认高清取帧，分离模型预览与图床原图 (@miaotouy)
- **PR #763** (2026-12-24): fix(bridge): 修复 Responses/Anthropic/Gemini 用户消息中的图片在协议转换时丢失 (@xfurqan0)
- **PR #762** (2026-12-23): fix(GuanLan): 修复回测开盘算仓前视偏差、T+1 退出信号延迟及双轨真分槽 (@atmyrx)
- **PR #761** (2026-12-23): feat(GuanLan): 新增观澜 v5.0.0 A股智能投研插件（默认禁用）及 AdminPanel 终端入口 (@atmyrx)
- **PR #760** (2026-12-23): feat(BilibiliFetch): 支持自定义 ASR 超时与 CDN 节点选择并优化 DASH 拉音并发 (@liukk222)
- **PR #759** (2026-12-23): fix(BilibiliFetch): 为内联快照补回按附件顺序排列的图床引用 (@miaotouy)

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

## X. Empirical Invariant Guard in BilibiliFetch.py

**RULE**:
When implementing operations in `Plugin/BilibiliFetch/BilibiliFetch.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lioensky/VCPToolBox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `74348220`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `Plugin/BilibiliFetch/BilibiliFetch.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
ASR_DOWNLOAD_TIMEOUT = 60.0
ASR_DASH_PHASE_BUDGET_SEC = 25.0
# 默认国内 UPOS 镜像（优先较稳定的 08c / hw，再回退 cos / ali）
ASR_CDN_DOMESTIC_HOSTS = (
    'upos-sz-mirror08c.bilivideo.com',
    'upos-sz-mirrorhw.bilivideo.com',
# 默认海外 CDN 镜像（优先 Akamai，再回退 aliov / hwov / cosov）
ASR_CDN_OVERSEAS_HOSTS = (
    'upos-hz-mirrorakam.akamaized.net',
    'upos-sz-mirroraliov.bilivideo.com',
    'upos-sz-mirrorhwov.bilivideo.com',
    'upos-sz-mirrorcosov.bilivideo.com',
)
# 向后兼容旧常量名
CHEESE_CDN_MIRROR_HOSTS = ASR_CDN_DOMESTIC_HOSTS
_CDN_HOST_RE = re.compile(r'^[a-z0-9](?:[a-z0-9-]*[a-z0-9])?(?:\.[a-z0-9](?:[a-z0-9-]*[a-z0-9])?)+$')


def _parse_positive_float(raw, default: float) -> tuple[float, bool]:
    """解析正数秒值；空值或非法值回退默认值，并返回是否命中有效自定义值。"""
    text = str(raw).strip() if raw is not None else ''
    if not text:
        return (default, False)
    try:
        value = float(text)
    except (TypeError, ValueError):
        return (default, False)
    if not math.isfinite(value) or value <= 0:
        return (default, False)
    return (value, True)


def _parse_bool_flag(raw, default: bool = False) -> bool:
    text = str(raw).strip().lower() if raw is not None else ''

```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
ASR_DASH_PHASE_BUDGET_SEC = 6.0
CHEESE_CDN_MIRROR_HOSTS = (
    'upos-sz-mirrorhw.bilivideo.com',
    'upos-sz-mirror08c.bilivideo.com',
    """把海外 CDN 节点（cosov / akam）展开为「原节点 + 国内 UPOS 镜像」候选。

    实测课堂 DASH 音频会落到 upos-sz-mirrorcosov.bilivideo.com（567）或
    upos-hz-mirrorakam.akamaized.net（403）。B 站签名不绑定 host，保持路径与
    签名 query 不变、只换 host 即可回退到 upos-sz-mirrorcos / ali /
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `74348220` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
