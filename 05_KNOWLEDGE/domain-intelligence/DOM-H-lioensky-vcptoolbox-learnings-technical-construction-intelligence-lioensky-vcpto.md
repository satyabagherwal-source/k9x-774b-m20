# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: lioensky-vcptoolbox-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lioensky-vcptoolbox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T06:31:41.593Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lioensky-vcptoolbox-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lioensky-vcptoolbox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T06:31:41.593Z`  
> **Learning ID**: `LEARN-EVO-lioensky-vcptoolbox-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lioensky-vcptoolbox-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lioensky-vcptoolbox-learnings.md`  
> **Source**: github ([https://github.com/lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox))  
> **Source Version**: `e933a45f`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T06:31:33.254Z  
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
> **Harvest Timestamp**: 2026-12-17T06:31:33.248Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lioensky/VCPToolBox`
- **Description**: VCP 部署在 AI 模型 API 与前端应用之间，是面向AGI OS开发和探索的工业级基建示范项目。通过统一指令协议、多层级持久化记忆、分布式插件引擎及多 Agent 协作框架，将原本“无状态、无记忆、无工具调用能力”的大语言模型，彻底改造成拥有永久自我意识、物理世界操作权及群体协作智能的完整智能体系统。
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 2487 stars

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
- **Issue #735** (2026-12-16): **fix(loop): 断点压缩跨回复接续找不到记录、存档失败后不重发**
  *Symptoms*: 本 PR 修三处断点压缩的问题，都会让一句话按完整历史发给上游，长话题里被模型以超出上下文窗口拒绝。  ## 问题  1. **接续记录找不到。** 下一句从后往前找最近一份接续记录，原来最多看 64 个契约点（`CARRY_SCAN_LIMIT`）。每一轮工具调用会产生批次结束标记，原生调用还有调用 ID，各算一个契约点；一条回复常有二三十轮工具。几条回复都没过压缩线、没写新记录时，最近的记录就退到 64 个之外，下一句找不到它。 2. **只等在路上的存档。** 最近的契约点对应的存档还在生成（上一条回复已经结束）时，下一句只接过这一份等它，没有先用更早的现成记录。这份存档失败了，就只能发完整历史。 3. **存档失败后不再重发。** 一条回复里存档失败一次，这条回复后面就不再发起存档；下一句接过来的存档失败了，状态停在“等待”，也不再自己发。另外，存档请求的总时限是 300 秒，而存档要写一万多 token，实测成功的中位 167 秒、最长 278 秒，网络稍慢就会把还在写的截掉，再用同一份请求重试一遍。  ## 复现  - 问题 1：长话题里先触发一次压缩，之后连续几条工具较多、但都没过压缩线的回复，使记录之后的契约点超过 64 个，再发下一句：日志里没有 `carry` 也没有 `carry_skipped`，请求按完整历史发出（实际约 95 万 token，记录在第 68 个契约点）。 - 问题 2、3：一条回复过压缩线发出存档后结束，存档还没回来时发下一句，让这份存档超时。日志里是 `carry`（`pending: true`），等存档失败后 `breakpoint` 记 `would_wait`，请求按完整历史发出（实际约 116 万 token；存档两次各 300 秒超时）。  ## 修改  都在 `modules/vcpLoop/breakpointCompaction.js`：  1. 去掉 64 的上限，往前看到底。为了不逐个读文件，每句先列一次 `loop-compaction/carry/` 目录，只有目录里有记录、或存档还在路上的契约点才读取和比对。匹配规则不变：仍取最近一个前缀未改动的记录。 2. 最近的存档还在路上时，接着往前找一条现成记录先拼上；在路上那份回来后，照原来的逻辑在首轮或下一个断点换成它。 3. 存档失败后：    - 同一份请求马上重试一次，只限卡住、超时、断网、429、5xx、模型这次没写出存档或返回了工具调用；其他 4xx（如 400）原样再发结果一样，不重试。    - 一条回复里失败后，下一个过压缩线的断点拿当时的消息重新发起；失败满 `LoopCompactionMaxFailures`（默认 2）次才停。原来失败一次就不再发起。    - 下一句接过来的存档失败了，清掉“在路上”的状态，按用量正常判断，过线就自己发起。    - 卡住改按“多久没收到数据”判断：新增 `LoopCompactionIdleMs`，默认 120 秒；总时限 `LoopCompactionTimeoutMs` 默认从 300 秒改为 900 秒，只作兜底。失败结果多一种 `stalled`。    - `checkpoint` 日志新增 `attemptChars`（每次尝试收到的字数）和 `firstByteMs`，分得清是卡住还是写得慢。 4. 存档请求不再跟着这条回复的“停止”或打断一起取消。存档是旁路的异步请求，写完后下一句照样接着用；原来回复一被打断，已经写了一半的存档就作废。主回复在等存档时（

- **Issue #734** (2026-12-15): **fix(stream): 支持上游 MALFORMED_RESPONSE 伴随思考空回的单次内存纠偏恢复**
  *Symptoms*: ## 背景与问题 当上游流式返回带有思考内容（`reasoning_content`）但正文为空，且以 `finish_reason: "stop"` + `native_finish_reason: "MALFORMED_RESPONSE"` 结束时： 1. `observePayload` 当前仅识别 `malformed_function_call`，未识别 `malformed_response`，导致带有 `finish_reason: "stop"` 的畸形终帧被提前透传给前端，且未走入单次内存纠偏恢复。 2. `processAIResponseStreamHelper` 此前要求 `!data.message.reasoning_content`，导致带有思考片段但正文为空的 `MALFORMED_RESPONSE` 无法触发 ToolLoop 内第 `1/1` 次纠偏补发，最终只能吐出 `[上游空回]`。  ## 改动内容 - **`modules/handlers/streamHandler.js`**：   - `observePayload` 同时识别 `malformed_function_call` 与 `malformed_response`，并记录真实 `malformedReason`（`MALFORMED_FUNCTION_CALL` / `MALFORMED_RESPONSE`），在终帧即拦截假 `finish_reason: "stop"`。   - `Hydrogen` 空 `content_filter` 规则保持原有 `!message.reasoning_content` 保守约束不变，显式标记为 `MALFORMED_FUNCTION_CALL`。   - `processAIResponseStreamHelper` 保持 `!data.content.trim()` 与单次（`1/1`）重试上限不变，仅对显式 `MALFORMED_RESPONSE`（且无 `hasPayloadError`、无可见正文）放开 `reasoning_content` 限制，注入中性纠偏提示；若二次仍失败，直接输出 `[ERROR] 上游生成失败：MALFORMED_RESPONSE...` 透传错误并结束流。 - **`tests/malformedFunctionRecovery.test.js`**：   - 补充 3 条回归单测，覆盖 `MALFORMED_RESPONSE` 带思考单次恢复、连续二次失败透传错误、以及 `Hydrogen content_filter` 带思考不误触发。  ## 验证情况 - 在基于 `upstream/main` (`661e4000`) 的干净 worktree 中执行：   - `node --check modules/handlers/streamHandler.js`、`node --check tests/malformedFunctionRecovery.test.js` 通过   - `node --test tests/malformedFunctionRecovery.test.js` **31/31 全部通过（0 fail）**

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

### Incident Patch 1: `5fb9c218` (2026-12-15)
**Commit Message**: fix(loop): 断点压缩存档失败后能重发，最近存档在路上时先用更早的记录

- 最近的存档还在路上时，先拼上更早的现成记录；在路上那份失败也不发完整历史
- 一条回复里存档失败后，下一个过线的断点重新发起，失败满 LoopCompactionMaxFailures（默认 2）次才停
- 下一句接过来的存档失败后，清掉“在路上”状态，过线就自己发起
- 同一份请求马上重试只限卡住、超时、断网、429、5xx、没写出存档；其他 4xx 和按停止不重试
- 卡住按 LoopCompactionIdleMs（默认 120 秒）没收到数据判断，总时限默认改为 900 秒
- checkpoint 日志新增 attemptChars、firstByteMs

**File**: `modules/vcpLoop/breakpointCompaction.js` (modified, +84/-24)
```diff
@@ -192,8 +192,12 @@ function parseConfig(env = process.env, override = null, prompt = null) {
     const W = Math.max(H, prompt?.waitLine ?? chat?.waitLine ?? envW);
     const maxPerReply = integer(env, 'LoopCompactionMaxPerReply', 3, 1, 20);
     const maxOutputTokens = integer(env, 'LoopCompactionMaxOutputTokens', 16000, 1, Number.MAX_SAFE_INTEGER);
-    const timeoutMs = integer(env, 'LoopCompactionTimeoutMs', 300000, 1, 2_147_483_647);
-    const config = { mode, H, W, maxPerReply, maxOutputTokens, timeoutMs };
+    // 存档要写一万多 token，实测成功的中位 167 秒、最长 278 秒，300 秒总时限会把还在写的截掉。
+    // 改成“多久没收到数据”判断卡住，总时限只兜底。
+    const timeoutMs = integer(env, 'LoopCompactionTimeoutMs', 900000, 1, 2_147_483_647);
+    const idleMs = integer(env, 'LoopCompactionIdleMs', 120000, 1, 2_147_483_647);
+    const maxFailures = integer(env, 'LoopCompactionMaxFailures', 2, 1, 20);
+    const config = { mode, H, W, maxPerReply, maxOutputTokens, timeoutMs, idleMs, maxFailures };
     if (chat) config.fromChat = { ...(chat.mode ? { mode: chat.mode } : {}), ...(chat.hardLine ? { H: chat.hardLine } : {}),
         ...(chat.waitLine ? { W: chat.waitLine } : {}) };
     if (prompt) config.fromPrompt = { mode: prompt.mode, ...(prompt.hardLine ? { H: prompt.hardLine } : {}),
@@ -297,7 +301,7 @@ function usageFields(usage) {
     };
 }
 
-async function readCheckpointStream(body) {
+async function readCheckpointStream(body, progress = {}) {
     const decoder = new TextDecoder();
     const text = [];
     const toolCalls = [];
@@ -320,7 +324,10 @@ async function readCheckpointStream(body) {
         if (chunk.usage) usage = chunk.usage;
         for (const choice of chunk.choices ?? []) {
             const { delta, finish_reason } = choice;
-            if (typeof delta?.content === 'string') text.push(delta.content);
+            if (typeof delta?.content === 'string') {
+                text.push(delta.content);
+                progress.chars = (progress.chars ?? 0) + delta.content.length;
+            }
             if (Array.isArray(delta?.tool_calls)) toolCalls.push(...delta.tool_calls);
             if (finish_reason) finishReason = finish_reason;
         }
@@ -336,6 +343,7 @@ async function readCheckpointStream(body) {
     }
 
     for await (const chunk of body ?? []) {
+        progress.onData?.();
         buffer += decoder.decode(chunk, { stream: true });
         if (readLines()) return { content: text.join(''), toolCalls, usage, finishReason };
     }
@@ -356,11 +364,25 @@ function checkpointResult({ content, toolCalls, finishReason }) {
     return checkpoint?.[1].trim() ? 'success' : 'no_checkpoint';
 }
 
-async function sendCheckpoint(upstream, body, timeoutMs, fetchCheckpoint) {
+// 卡住按“多久没收到数据”判断（idleMs），总时限（timeoutMs）只兜底。
+// 失败时记下收到了多少字，分得清是卡住还是写得慢。按“停止”仍和这条回复一起取消。
+async function sendCheckpoint(upstream, body, { timeoutMs, idleMs = timeoutMs }, fetchCheckpoint, now = Date.now) {
     const timeout = new AbortController();
-    const signals = upstream.signal ? [upstream.signal, timeout.signal] : [timeout.signal];
-    const signal = AbortSignal.any(signals);
+    const signal = upstream.signal ? AbortSignal.any([upstream.signal, timeout.signal]) : timeout.signal;
+    const startedAt = now();
+    const progress = { chars: 0, firstByteMs: null, stalled: false };
     const timer = setTimeout(() => timeout.abort(), timeoutMs);
+    let idle = null;
+    const armIdle = () => {
+        clearTimeout(idle);
+        idle = setTimeout(() => { progress.stalled = true; timeout.abort(); }, idleMs);
+    };
+    progress.onData = () => {
+        if (progress.firstByteMs === null) progress.firstByteMs = now() - startedAt;
+        armIdle();
+    };
+    armIdle();
+    const fail = result => ({ result, chars: progress.chars, firstByteMs: progress.firstByteMs });
 
     try {
         signal.throwIfAborted();
@@ -376,19 +398,28 @@ async function sendCheckpoint(upstream, body, timeoutMs, fetchCheckpoint) {
         if (!response.ok) {
             await response.body?.cancel().catch(() => {});
             signal.throwIfAborted();
-            return { result: 'http_' + response.status };
+            return fail('http_' + response.status);
         }
 
-        const output = await readCheckpointStream(response.body);
+        const output = await readCheckpointStream(response.body, progress);
         signal.throwIfAborted();
-        return { ...output, result: checkpointResult(output) };
+        return { ...output, result: checkpointResult(output), chars: progress.chars, firstByteMs: progress.firstByteMs };
     } catch {
-        return { result: upstream.signal?.aborted ? 'aborted' : timeout.signal.aborted ? 'timeout' : 'network' };
+        return fail(upstream.signal?.aborted ? 'aborted' : !timeout.signal.aborted ? 'network'
+            : progress.stalled ? 'stalled' : 'timeout');
     } finally {
         clearTimeout(timer);
+        clearTimeout(idle);
     }
 }
 
+// 哪些失败值得马上用同一份请求再试一次：卡住、超时、断网、限流、服务端错误，以及模型这次
```

**File**: `tests/breakpointCompaction.test.js` (modified, +4/-4)
```diff
@@ -20,10 +20,10 @@ function observe({ env = {}, requestId = 'r1', write, now } = {}) {
 
 test('解析默认值和绝对 token 数，每个非法配置项只告警一次', t => {
     const warnings = t.mock.method(console, 'warn', () => {});
-    assert.deepEqual(parseConfig({}), { mode: 'off', H: 150000, W: 400000, maxPerReply: 3, maxOutputTokens: 16000, timeoutMs: 300000 });
+    assert.deepEqual(parseConfig({}), { mode: 'off', H: 150000, W: 400000, maxPerReply: 3, maxOutputTokens: 16000, timeoutMs: 900000, idleMs: 120000, maxFailures: 2 });
     assert.deepEqual(parseConfig({
         LoopCompaction: 'observe', LoopCompactionHardLine: '300001', LoopCompactionMaxPerReply: '7',
-    }), { mode: 'observe', H: 300001, W: 450001, maxPerReply: 7, maxOutputTokens: 16000, timeoutMs: 300000 });
+    }), { mode: 'observe', H: 300001, W: 450001, maxPerReply: 7, maxOutputTokens: 16000, timeoutMs: 900000, idleMs: 120000, maxFailures: 2 });
     // 压缩线本身就是开始存档的线，没有单独的预备线
     assert.equal(parseConfig({ LoopCompactionHardLine: '12000', LoopCompactionPreLine: '5000' }).H, 12000);
     assert.equal(parseConfig({ LoopCompaction: 'request' }).mode, 'request');
@@ -33,15 +33,15 @@ test('解析默认值和绝对 token 数，每个非法配置项只告警一次'
         LoopCompaction: 'enforce', LoopCompactionHardLine: '1e5', LoopCompactionMaxPerReply: '21',
     };
     for (let index = 0; index < 2; index++) {
-        assert.deepEqual(parseConfig(bad), { mode: 'off', H: 150000, W: 400000, maxPerReply: 3, maxOutputTokens: 16000, timeoutMs: 300000 });
+        assert.deepEqual(parseConfig(bad), { mode: 'off', H: 150000, W: 400000, maxPerReply: 3, maxOutputTokens: 16000, timeoutMs: 900000, idleMs: 120000, maxFailures: 2 });
     }
     assert.equal(warnings.mock.callCount(), 3);
 });
 
 test('Chat 设置随请求带来的开关和压缩线优先于 config.env，不认的值照 config.env', () => {
     const env = { LoopCompaction: 'observe', LoopCompactionHardLine: '300000' };
     assert.deepEqual(parseConfig(env, { mode: 'on', hardLine: 120000 }),
-        { mode: 'on', H: 120000, W: 400000, maxPerReply: 3, maxOutputTokens: 16000, timeoutMs: 300000, fromChat: { mode: 'on', H: 120000 } });
+        { mode: 'on', H: 120000, W: 400000, maxPerReply: 3, maxOutputTokens: 16000, timeoutMs: 900000, idleMs: 120000, maxFailures: 2, fromChat: { mode: 'on', H: 120000 } });
     // 等待线：默认 40 万和压缩线 1.5 倍取大；Chat 填了用 Chat 的，但不低于压缩线
     assert.equal(parseConfig({}, { mode: 'on', hardLine: 300000 }).W, 450000);
     assert.equal(parseConfig({}, { mode: 'on', hardLine: 150000, waitLine: 200000 }).W, 200000);
```

**File**: `tests/breakpointCompactionCarry.test.js` (modified, +54/-0)
```diff
@@ -263,6 +263,60 @@ test('回复先于存档结束：下一句进来接过在路上的存档，回
     assert.ok(fs.existsSync(path.join(t.root, 'loop-compaction', 'carry', carryKey('A1') + '.json'))); // 回来后也记下了
 });
 
+test('最新的存档还在路上：先拼上更早的现成记录；在路上那份失败了也不发完整历史', async () => {
+    const gate = deferred();
+    let n = 0;
+    const t = setup({ fetch: () => (++n === 1 ? Promise.resolve(archiveStream())
+        : gate.promise.then(() => new Response('busy', { status: 500 }))) });
+    const raw = history();
+    const first = await compactedReply(t, raw, { anchors: ['A1', 'A2'] });
+    const raw2 = [...raw, first, { role: 'user', content: '接着做' }];
+    const second = await compactedReply(t, raw2, { anchors: ['B1', 'B2'], tail: '第二条完毕。', wait: false });
+
+    const raw3 = [...raw2, second, { role: 'user', content: '第三句' }];
+    const loop = t.make();
+    loop.noteRequestIn(raw3);
+    const messages = structuredClone(raw3);
+    assert.equal(loop.carryInto(messages), true);
+    assert.ok(messages[1].content.startsWith(ARCHIVE_PREFIX));
+    assert.ok(messages.length < raw3.length);
+    const carries = t.rows.filter(row => row.type === 'carry');
+    assert.equal(carries.at(-2).anchor, 'A1');
+    assert.equal(carries.at(-2).fallbackFor, 'B1');
+    assert.equal(carries.at(-1).anchor, 'B1');
+    assert.equal(carries.at(-1).pending, true);
+
+    gate.resolve();
+    await settle(t.rows, 'checkpoint', 2);
+    await loop.atRequestStart({ body: { model: 'm', messages }, messages });
+    assert.ok(messages[1].content.startsWith(ARCHIVE_PREFIX)); // B1 那份失败了，A1 的拼接还在
+    assert.deepEqual(messages.at(-1), { role: 'user', content: '第三句' });
+});
+
+test('接过来的存档失败了：这一句马上自己重发，不停在“等待”，回来后拼上', async () => {
+    const gate = deferred();
+    let n = 0;
+    const t = setup({ fetch: () => (++n <= 2 ? gate.promise.then(() => new Response('busy', { status: 500 }))
+        : Promise.resolve(archiveStream())) });
+    const raw = history();
+    const stored = await compactedReply(t, raw, { wait: false });
+
+    const loop = t.make();
+    const raw2 = [...raw, stored, { role: 'user', content: '下一句' }];
+    loop.noteRequestIn(raw2);
+    const messages = structuredClone(raw2);
+    assert.equal(loop.carryInto(messages), false); // 没有更早的记录可退，只能先等在路上的
+    gate.resolve();
+    // 用量过等待线：先等接过来的那份（失败），再自己发一份、等它回来拼上
+    const big = { model: 'm', messages: [{ role: 'user', content: '字'.repeat(60000) }] };
+    assert.equal(await loop.atRequestStart({ body: big, messages }), true);
+    assert.equal(n, 3);
+    const starts = t.rows.filter(row => row.type === 'breakpoint' && row.kind === 'request_in');
+    assert.equal(starts.at(-1).decision, 'would_start');
+    assert.ok(messages[1].content.startsWith(ARCHIVE_PREFIX));
+    assert.deepEqual(messages.at(-1), { role: 'user', content: '下一句' });
+});
+
 test('新的一句是断点：过压缩线和首轮一起发存档，契约点取历史里最后一个批次；过等待线先等存档拼好再发', async () => {
     const t = setup();
     const raw = [SYSTEM, { role: 'user', content: '读文件' },
```

**File**: `tests/breakpointCompactionRequest.test.js` (modified, +54/-2)
```diff
@@ -114,7 +114,7 @@ test('成功时存档写文件，记录用户原话是否原样保留', async ()
     assert.match(fs.readFileSync(file, 'utf8'), /context_checkpoint/);
 });
 
-test('返回工具调用记为失败、重试一次后放弃，本条回复不再发起，也绝不执行', async () => {
+test('返回工具调用记为失败、马上重试一次；下一个过线的断点再发一次，失败满两次后本条回复不再发起，也绝不执行', async () => {
     let count = 0;
     const fetch = async () => {
         count++;
@@ -132,10 +132,62 @@ test('返回工具调用记为失败、重试一次后放弃，本条回复不
     assert.equal(count, 2);
     // 模块里没有任何工具执行入口：只读输出、分类
     assert.equal(/toolExecutor|processToolCall|executeAll/.test(fs.readFileSync(require.resolve('../modules/vcpLoop/breakpointCompaction'), 'utf8')), false);
-    loop.noteSent({ round: 4, sentCount: 8, loopCount: 8, body: sentBody() });
+    // 第一次失败后，下一个过线的断点拿新的消息重发
+    loop.noteSent({ round: 2, sentCount: 4, loopCount: 4, body: sentBody() });
     loop.noteUsage({ prompt_tokens: 19000, completion_tokens: 10 });
+    assert.equal(loop.atBreakpoint({ kind: 'tool', gateBusy: false }).decision, 'would_start');
+    for (let i = 0; i < 200 && rows.filter(r => r.type === 'checkpoint').length < 2; i++) await new Promise(r => setTimeout(r, 5));
+    assert.equal(count, 4);
+    // 失败满两次：不再发
+    loop.noteSent({ round: 3, sentCount: 6, loopCount: 6, body: sentBody() });
+    loop.noteUsage({ prompt_tokens: 20000, completion_tokens: 10 });
     assert.equal(loop.atBreakpoint({ kind: 'tool', gateBusy: false }).decision, 'skipped_checkpoint_failure');
+    assert.equal(count, 4);
+});
+
+test('流在中途卡住（一段时间没数据）记 stalled 并重试，记下收到了多少字；写得慢但一直有数据的不截断', async () => {
+    const encoder = new TextEncoder();
+    const chunk = text => encoder.encode('data: ' + JSON.stringify({ choices: [{ index: 0, delta: { content: text }, finish_reason: null }] }) + '\n\n');
+    let count = 0;
+    // 先给一段，然后不再有数据
+    const stalls = async (_url, init) => {
+        count++;
+        const body = new ReadableStream({
+            start(controller) {
+                controller.enqueue(chunk('<context_checkpoint>写了一半'));
+                init.signal.addEventListener('abort', () => controller.error(init.signal.reason));
+            },
+        });
+        return new Response(body, { status: 200 });
+    };
+    const stalled = setup({ fetch: stalls, env: { LoopCompactionIdleMs: '40', LoopCompactionTimeoutMs: '5000' } });
+    runRound(stalled.loop);
+    await settle(stalled.rows);
+    const row = stalled.rows.find(r => r.type === 'checkpoint');
+    assert.deepEqual(row.attemptResults, ['stalled', 'stalled']);
+    assert.deepEqual(row.attemptChars, [24, 24]);
+    assert.equal(typeof row.firstByteMs, 'number');
     assert.equal(count, 2);
+
+    // 每 20 毫秒来一点，总共 200 毫秒，超过空闲时限 60 毫秒的几倍：照样写完
+    const slowButSteady = async () => {
+        const parts = ['<context_checkpoint>\n', '### 1. 目标\n', '- 继续\n', ...Array(6).fill('…'), '\n</context_checkpoint>'];
+        const body = new ReadableStream({
+            async start(controller) {
+                for (const part of parts) {
+                    await new Promise(r => setTimeout(r, 20));
+                    controller.enqueue(chunk(part));
+                }
+                controller.enqueue(encoder.encode('data: [DONE]\n\n'));
+                controller.close();
+            },
+        });
+        return new Response(body, { status: 200 });
+    };
+    const steady = setup({ fetch: slowButSteady, env: { LoopCompactionIdleMs: '60', LoopCompactionTimeoutMs: '5000' } });
+    runRound(steady.loop);
+    await settle(steady.rows);
+    assert.equal(steady.rows.find(r => r.type === 'checkpoint').result, 'success');
 });
 
 test('失败分类：没有存档块、HTTP 错误', async () => {
```

---

### Incident Patch 2: `e933a45f` (2026-12-16)
**Commit Message**: Merge pull request #735 from CI-IISATO/fix/compaction-carry-scan

fix(loop): 断点压缩跨回复接续找不到记录、存档失败后不重发

**File**: `modules/vcpLoop/breakpointCompaction.js` (modified, +113/-33)
```diff
@@ -20,7 +20,6 @@ const warned = new Set();
 // 之后的消息照 Chat 发来的保留。不需要会话 ID，后台重启也接得上；在契约点之后编辑、删除、重新生成都不影响它，
 // 在它之前改过就往前找更早的契约点，都找不到就照 Chat 的完整历史发，到线了重新压缩。
 const CARRY_RETENTION_MS = 7 * 24 * 60 * 60 * 1000;
-const CARRY_SCAN_LIMIT = 64; // 每句最多往前看这么多个批次
 const BATCH_END_PATTERN = /<<<\[VCP_TOOL_BATCH_END:([^\]\r\n]+)\]>>>/g;
 // 还在路上的存档，按契约点记下，下一句进来可以接着等；只在内存里，后台重启就丢（下一句重新压缩）。
 const carryJobs = new Map();
@@ -72,6 +71,15 @@ function carryFile(env, key) {
     return path.join(logDir(env), 'carry', key + '.json');
 }
 
+function carryKeys(env) {
+    try {
+        return new Set(fs.readdirSync(path.join(logDir(env), 'carry'))
+            .filter(name => name.endsWith('.json')).map(name => name.slice(0, -5)));
+    } catch {
+        return new Set();
+    }
+}
+
 function carryRead(env, key, now) {
     try {
         const file = carryFile(env, key);
@@ -184,8 +192,12 @@ function parseConfig(env = process.env, override = null, prompt = null) {
     const W = Math.max(H, prompt?.waitLine ?? chat?.waitLine ?? envW);
     const maxPerReply = integer(env, 'LoopCompactionMaxPerReply', 3, 1, 20);
     const maxOutputTokens = integer(env, 'LoopCompactionMaxOutputTokens', 16000, 1, Number.MAX_SAFE_INTEGER);
-    const timeoutMs = integer(env, 'LoopCompactionTimeoutMs', 300000, 1, 2_147_483_647);
-    const config = { mode, H, W, maxPerReply, maxOutputTokens, timeoutMs };
+    // 存档要写一万多 token，实测成功的中位 167 秒、最长 278 秒，300 秒总时限会把还在写的截掉。
+    // 改成“多久没收到数据”判断卡住，总时限只兜底。
+    const timeoutMs = integer(env, 'LoopCompactionTimeoutMs', 900000, 1, 2_147_483_647);
+    const idleMs = integer(env, 'LoopCompactionIdleMs', 120000, 1, 2_147_483_647);
+    const maxFailures = integer(env, 'LoopCompactionMaxFailures', 2, 1, 20);
+    const config = { mode, H, W, maxPerReply, maxOutputTokens, timeoutMs, idleMs, maxFailures };
     if (chat) config.fromChat = { ...(chat.mode ? { mode: chat.mode } : {}), ...(chat.hardLine ? { H: chat.hardLine } : {}),
         ...(chat.waitLine ? { W: chat.waitLine } : {}) };
     if (prompt) config.fromPrompt = { mode: prompt.mode, ...(prompt.hardLine ? { H: prompt.hardLine } : {}),
@@ -289,7 +301,7 @@ function usageFields(usage) {
     };
 }
 
-async function readCheckpointStream(body) {
+async function readCheckpointStream(body, progress = {}) {
     const decoder = new TextDecoder();
     const text = [];
     const toolCalls = [];
@@ -312,7 +324,10 @@ async function readCheckpointStream(body) {
         if (chunk.usage) usage = chunk.usage;
         for (const choice of chunk.choices ?? []) {
             const { delta, finish_reason } = choice;
-            if (typeof delta?.content === 'string') text.push(delta.content);
+            if (typeof delta?.content === 'string') {
+                text.push(delta.content);
+                progress.chars = (progress.chars ?? 0) + delta.content.length;
+            }
             if (Array.isArray(delta?.tool_calls)) toolCalls.push(...delta.tool_calls);
             if (finish_reason) finishReason = finish_reason;
         }
@@ -328,6 +343,7 @@ async function readCheckpointStream(body) {
     }
 
     for await (const chunk of body ?? []) {
+        progress.onData?.();
         buffer += decoder.decode(chunk, { stream: true });
         if (readLines()) return { content: text.join(''), toolCalls, usage, finishReason };
     }
@@ -348,11 +364,26 @@ function checkpointResult({ content, toolCalls, finishReason }) {
     return checkpoint?.[1].trim() ? 'success' : 'no_checkpoint';
 }
 
-async function sendCheckpoint(upstream, body, timeoutMs, fetchCheckpoint) {
+// 卡住按“多久没收到数据”判断（idleMs），总时限（timeoutMs）只兜底。
+// 失败时记下收到了多少字，分得清是卡住还是写得慢。
+// 存档是旁路的异步请求，不跟这条回复的“停止”或打断一起取消：写完了下一句照样接着用。
+async function sendCheckpoint(upstream, body, { timeoutMs, idleMs = timeoutMs }, fetchCheckpoint, now = Date.now) {
     const timeout = new AbortController();
-    const signals = upstream.signal ? [upstream.signal, timeout.signal] : [timeout.signal];
-    const signal = AbortSignal.any(signals);
+    const signal = timeout.signal;
+    const startedAt = now();
+    const progress = { chars: 0, firstByteMs: null, stalled: false };
     const timer = setTimeout(() => timeout.abort(), timeoutMs);
+    let idle = null;
+    const armIdle = () => {
+        clearTimeout(idle);
+        idle = setTimeout(() => { progress.stalled = true; timeout.abort(); }, idleMs);
+    };
+    progress.onData = () => {
+        if (progress.firstByteMs === null) progress.firstByteMs = now() - startedAt;
+        armIdle();
+    };
+    armIdle();
+    const fail = result => ({ result, chars: progress.chars, firstByteMs: progress.firstByteMs });
 
     try {
         signal.throwIfAborted();
@@ -368,19 +399,27 @@ async function sendCheckpoint(upstream, body, timeoutMs, fetchCheckpoint) {
         if (!response.ok) {
             await response.body?.cancel().catch(() => {});
             signal.throwIfAborted();
-            return { result: 'http_' + response.status };
+            return fai
```

**File**: `tests/breakpointCompaction.test.js` (modified, +4/-4)
```diff
@@ -20,10 +20,10 @@ function observe({ env = {}, requestId = 'r1', write, now } = {}) {
 
 test('解析默认值和绝对 token 数，每个非法配置项只告警一次', t => {
     const warnings = t.mock.method(console, 'warn', () => {});
-    assert.deepEqual(parseConfig({}), { mode: 'off', H: 150000, W: 400000, maxPerReply: 3, maxOutputTokens: 16000, timeoutMs: 300000 });
+    assert.deepEqual(parseConfig({}), { mode: 'off', H: 150000, W: 400000, maxPerReply: 3, maxOutputTokens: 16000, timeoutMs: 900000, idleMs: 120000, maxFailures: 2 });
     assert.deepEqual(parseConfig({
         LoopCompaction: 'observe', LoopCompactionHardLine: '300001', LoopCompactionMaxPerReply: '7',
-    }), { mode: 'observe', H: 300001, W: 450001, maxPerReply: 7, maxOutputTokens: 16000, timeoutMs: 300000 });
+    }), { mode: 'observe', H: 300001, W: 450001, maxPerReply: 7, maxOutputTokens: 16000, timeoutMs: 900000, idleMs: 120000, maxFailures: 2 });
     // 压缩线本身就是开始存档的线，没有单独的预备线
     assert.equal(parseConfig({ LoopCompactionHardLine: '12000', LoopCompactionPreLine: '5000' }).H, 12000);
     assert.equal(parseConfig({ LoopCompaction: 'request' }).mode, 'request');
@@ -33,15 +33,15 @@ test('解析默认值和绝对 token 数，每个非法配置项只告警一次'
         LoopCompaction: 'enforce', LoopCompactionHardLine: '1e5', LoopCompactionMaxPerReply: '21',
     };
     for (let index = 0; index < 2; index++) {
-        assert.deepEqual(parseConfig(bad), { mode: 'off', H: 150000, W: 400000, maxPerReply: 3, maxOutputTokens: 16000, timeoutMs: 300000 });
+        assert.deepEqual(parseConfig(bad), { mode: 'off', H: 150000, W: 400000, maxPerReply: 3, maxOutputTokens: 16000, timeoutMs: 900000, idleMs: 120000, maxFailures: 2 });
     }
     assert.equal(warnings.mock.callCount(), 3);
 });
 
 test('Chat 设置随请求带来的开关和压缩线优先于 config.env，不认的值照 config.env', () => {
     const env = { LoopCompaction: 'observe', LoopCompactionHardLine: '300000' };
     assert.deepEqual(parseConfig(env, { mode: 'on', hardLine: 120000 }),
-        { mode: 'on', H: 120000, W: 400000, maxPerReply: 3, maxOutputTokens: 16000, timeoutMs: 300000, fromChat: { mode: 'on', H: 120000 } });
+        { mode: 'on', H: 120000, W: 400000, maxPerReply: 3, maxOutputTokens: 16000, timeoutMs: 900000, idleMs: 120000, maxFailures: 2, fromChat: { mode: 'on', H: 120000 } });
     // 等待线：默认 40 万和压缩线 1.5 倍取大；Chat 填了用 Chat 的，但不低于压缩线
     assert.equal(parseConfig({}, { mode: 'on', hardLine: 300000 }).W, 450000);
     assert.equal(parseConfig({}, { mode: 'on', hardLine: 150000, waitLine: 200000 }).W, 200000);
```

**File**: `tests/breakpointCompactionCarry.test.js` (modified, +70/-0)
```diff
@@ -263,6 +263,60 @@ test('回复先于存档结束：下一句进来接过在路上的存档，回
     assert.ok(fs.existsSync(path.join(t.root, 'loop-compaction', 'carry', carryKey('A1') + '.json'))); // 回来后也记下了
 });
 
+test('最新的存档还在路上：先拼上更早的现成记录；在路上那份失败了也不发完整历史', async () => {
+    const gate = deferred();
+    let n = 0;
+    const t = setup({ fetch: () => (++n === 1 ? Promise.resolve(archiveStream())
+        : gate.promise.then(() => new Response('busy', { status: 500 }))) });
+    const raw = history();
+    const first = await compactedReply(t, raw, { anchors: ['A1', 'A2'] });
+    const raw2 = [...raw, first, { role: 'user', content: '接着做' }];
+    const second = await compactedReply(t, raw2, { anchors: ['B1', 'B2'], tail: '第二条完毕。', wait: false });
+
+    const raw3 = [...raw2, second, { role: 'user', content: '第三句' }];
+    const loop = t.make();
+    loop.noteRequestIn(raw3);
+    const messages = structuredClone(raw3);
+    assert.equal(loop.carryInto(messages), true);
+    assert.ok(messages[1].content.startsWith(ARCHIVE_PREFIX));
+    assert.ok(messages.length < raw3.length);
+    const carries = t.rows.filter(row => row.type === 'carry');
+    assert.equal(carries.at(-2).anchor, 'A1');
+    assert.equal(carries.at(-2).fallbackFor, 'B1');
+    assert.equal(carries.at(-1).anchor, 'B1');
+    assert.equal(carries.at(-1).pending, true);
+
+    gate.resolve();
+    await settle(t.rows, 'checkpoint', 2);
+    await loop.atRequestStart({ body: { model: 'm', messages }, messages });
+    assert.ok(messages[1].content.startsWith(ARCHIVE_PREFIX)); // B1 那份失败了，A1 的拼接还在
+    assert.deepEqual(messages.at(-1), { role: 'user', content: '第三句' });
+});
+
+test('接过来的存档失败了：这一句马上自己重发，不停在“等待”，回来后拼上', async () => {
+    const gate = deferred();
+    let n = 0;
+    const t = setup({ fetch: () => (++n <= 2 ? gate.promise.then(() => new Response('busy', { status: 500 }))
+        : Promise.resolve(archiveStream())) });
+    const raw = history();
+    const stored = await compactedReply(t, raw, { wait: false });
+
+    const loop = t.make();
+    const raw2 = [...raw, stored, { role: 'user', content: '下一句' }];
+    loop.noteRequestIn(raw2);
+    const messages = structuredClone(raw2);
+    assert.equal(loop.carryInto(messages), false); // 没有更早的记录可退，只能先等在路上的
+    gate.resolve();
+    // 用量过等待线：先等接过来的那份（失败），再自己发一份、等它回来拼上
+    const big = { model: 'm', messages: [{ role: 'user', content: '字'.repeat(60000) }] };
+    assert.equal(await loop.atRequestStart({ body: big, messages }), true);
+    assert.equal(n, 3);
+    const starts = t.rows.filter(row => row.type === 'breakpoint' && row.kind === 'request_in');
+    assert.equal(starts.at(-1).decision, 'would_start');
+    assert.ok(messages[1].content.startsWith(ARCHIVE_PREFIX));
+    assert.deepEqual(messages.at(-1), { role: 'user', content: '下一句' });
+});
+
 test('新的一句是断点：过压缩线和首轮一起发存档，契约点取历史里最后一个批次；过等待线先等存档拼好再发', async () => {
     const t = setup();
     const raw = [SYSTEM, { role: 'user', content: '读文件' },
@@ -355,3 +409,19 @@ test('原生调用：契约点所在回复之前的历史改过，不接', async
     assert.equal(loop.carryInto(structuredClone(raw2)), false);
     assert.equal(t.rows.findLast(row => row.type === 'carry_skipped').reason, 'history_changed');
 });
+
+test('契约点之后又有几条长回复（上百个批次）：照样找到那条记录接上', async () => {
+    const t = setup();
+    const raw = history();
+    const stored = await compactedReply(t, raw);
+    const many = Array.from({ length: 120 }, (_, i) => `第 ${i} 轮。${batch('L' + i)}`).join('');
+    const later = [...raw, stored,
+        { role: 'user', content: '接着做' }, { role: 'assistant', content: many },
+        { role: 'user', content: '再接着' }];
+    const loop = t.make();
+    loop.noteRequestIn(later);
+    const messages = structuredClone(later);
+    assert.equal(loop.carryInto(messages), true);
+    assert.equal(t.rows.find(row => row.type === 'carry').anchor, 'A1');
+    assert.deepEqual(messages.slice(-3), later.slice(-3));
+});
```

**File**: `tests/breakpointCompactionRequest.test.js` (modified, +72/-5)
```diff
@@ -114,7 +114,7 @@ test('成功时存档写文件，记录用户原话是否原样保留', async ()
     assert.match(fs.readFileSync(file, 'utf8'), /context_checkpoint/);
 });
 
-test('返回工具调用记为失败、重试一次后放弃，本条回复不再发起，也绝不执行', async () => {
+test('返回工具调用记为失败、马上重试一次；下一个过线的断点再发一次，失败满两次后本条回复不再发起，也绝不执行', async () => {
     let count = 0;
     const fetch = async () => {
         count++;
@@ -132,10 +132,62 @@ test('返回工具调用记为失败、重试一次后放弃，本条回复不
     assert.equal(count, 2);
     // 模块里没有任何工具执行入口：只读输出、分类
     assert.equal(/toolExecutor|processToolCall|executeAll/.test(fs.readFileSync(require.resolve('../modules/vcpLoop/breakpointCompaction'), 'utf8')), false);
-    loop.noteSent({ round: 4, sentCount: 8, loopCount: 8, body: sentBody() });
+    // 第一次失败后，下一个过线的断点拿新的消息重发
+    loop.noteSent({ round: 2, sentCount: 4, loopCount: 4, body: sentBody() });
     loop.noteUsage({ prompt_tokens: 19000, completion_tokens: 10 });
+    assert.equal(loop.atBreakpoint({ kind: 'tool', gateBusy: false }).decision, 'would_start');
+    for (let i = 0; i < 200 && rows.filter(r => r.type === 'checkpoint').length < 2; i++) await new Promise(r => setTimeout(r, 5));
+    assert.equal(count, 4);
+    // 失败满两次：不再发
+    loop.noteSent({ round: 3, sentCount: 6, loopCount: 6, body: sentBody() });
+    loop.noteUsage({ prompt_tokens: 20000, completion_tokens: 10 });
     assert.equal(loop.atBreakpoint({ kind: 'tool', gateBusy: false }).decision, 'skipped_checkpoint_failure');
+    assert.equal(count, 4);
+});
+
+test('流在中途卡住（一段时间没数据）记 stalled 并重试，记下收到了多少字；写得慢但一直有数据的不截断', async () => {
+    const encoder = new TextEncoder();
+    const chunk = text => encoder.encode('data: ' + JSON.stringify({ choices: [{ index: 0, delta: { content: text }, finish_reason: null }] }) + '\n\n');
+    let count = 0;
+    // 先给一段，然后不再有数据
+    const stalls = async (_url, init) => {
+        count++;
+        const body = new ReadableStream({
+            start(controller) {
+                controller.enqueue(chunk('<context_checkpoint>写了一半'));
+                init.signal.addEventListener('abort', () => controller.error(init.signal.reason));
+            },
+        });
+        return new Response(body, { status: 200 });
+    };
+    const stalled = setup({ fetch: stalls, env: { LoopCompactionIdleMs: '40', LoopCompactionTimeoutMs: '5000' } });
+    runRound(stalled.loop);
+    await settle(stalled.rows);
+    const row = stalled.rows.find(r => r.type === 'checkpoint');
+    assert.deepEqual(row.attemptResults, ['stalled', 'stalled']);
+    assert.deepEqual(row.attemptChars, [24, 24]);
+    assert.equal(typeof row.firstByteMs, 'number');
     assert.equal(count, 2);
+
+    // 每 20 毫秒来一点，总共 200 毫秒，超过空闲时限 60 毫秒的几倍：照样写完
+    const slowButSteady = async () => {
+        const parts = ['<context_checkpoint>\n', '### 1. 目标\n', '- 继续\n', ...Array(6).fill('…'), '\n</context_checkpoint>'];
+        const body = new ReadableStream({
+            async start(controller) {
+                for (const part of parts) {
+                    await new Promise(r => setTimeout(r, 20));
+                    controller.enqueue(chunk(part));
+                }
+                controller.enqueue(encoder.encode('data: [DONE]\n\n'));
+                controller.close();
+            },
+        });
+        return new Response(body, { status: 200 });
+    };
+    const steady = setup({ fetch: slowButSteady, env: { LoopCompactionIdleMs: '60', LoopCompactionTimeoutMs: '5000' } });
+    runRound(steady.loop);
+    await settle(steady.rows);
+    assert.equal(steady.rows.find(r => r.type === 'checkpoint').result, 'success');
 });
 
 test('失败分类：没有存档块、HTTP 错误', async () => {
@@ -151,19 +203,34 @@ test('失败分类：没有存档块、HTTP 错误', async () => {
     }
 });
 
-test('按“停止”时存档请求一起中止，不重试；超时记 timeout', async () => {
+test('按“停止”不取消在跑的存档，写完照常记下；等存档的主回复按停止马上不等；超时记 timeout', async () => {
     let count = 0;
     const hang = async (_url, init) => {
         count++;
         return new Promise((_, reject) => init.signal.addEventListener('abort', () => reject(init.signal.reason)));
     };
-    const stopped = setup({ fetch: hang });
+    let release;
+    const stopped = setup({ fetch: (_url, init) => {
+        count++;
+        return new Promise((resolve, reject) => {
+            release = () => resolve(okStream());
+            init.signal.addEventListener('abort', () => reject(init.signal.reason));
+        });
+    }, env: { LoopCompaction: 'on', LoopCompactionWaitLine: '20000' } });
     runRound(stopped.loop);
     await new Promise(r => setTimeout(r, 20));
+    // 过等待线、主回复在等存档时按停止：马上不等
+    stopped.loop.noteSent({ round: 2, sentCount: 4, loopCount: 4, body: sentBody() });
+    stopped.loop.noteUsage({ prompt_tokens: 25000, completion_tokens: 10 });
+    const waiting = stopped.loop.spliceAt([]);
     stopped.controller.abort();
+    await waiting;
+    assert.equal(stopped.rows.some(r => r.type === 'checkpoint'), false); // 存档还在写
+    release();
     await settle(stopped.rows);
-    assert.equal(stopped.rows.find(r => r.type === 'checkpoint').result
```

---

### Incident Patch 3: `c261e237` (2026-12-15)
**Commit Message**: fix(loop): 按停止不再取消在跑的断点压缩存档

存档是旁路的异步请求，写完了下一句照样接着用；主回复在等存档时按停止，主回复马上不等。

**File**: `modules/vcpLoop/breakpointCompaction.js` (modified, +17/-9)
```diff
@@ -365,10 +365,11 @@ function checkpointResult({ content, toolCalls, finishReason }) {
 }
 
 // 卡住按“多久没收到数据”判断（idleMs），总时限（timeoutMs）只兜底。
-// 失败时记下收到了多少字，分得清是卡住还是写得慢。按“停止”仍和这条回复一起取消。
+// 失败时记下收到了多少字，分得清是卡住还是写得慢。
+// 存档是旁路的异步请求，不跟这条回复的“停止”或打断一起取消：写完了下一句照样接着用。
 async function sendCheckpoint(upstream, body, { timeoutMs, idleMs = timeoutMs }, fetchCheckpoint, now = Date.now) {
     const timeout = new AbortController();
-    const signal = upstream.signal ? AbortSignal.any([upstream.signal, timeout.signal]) : timeout.signal;
+    const signal = timeout.signal;
     const startedAt = now();
     const progress = { chars: 0, firstByteMs: null, stalled: false };
     const timer = setTimeout(() => timeout.abort(), timeoutMs);
@@ -405,16 +406,15 @@ async function sendCheckpoint(upstream, body, { timeoutMs, idleMs = timeoutMs },
         signal.throwIfAborted();
         return { ...output, result: checkpointResult(output), chars: progress.chars, firstByteMs: progress.firstByteMs };
     } catch {
-        return fail(upstream.signal?.aborted ? 'aborted' : !timeout.signal.aborted ? 'network'
-            : progress.stalled ? 'stalled' : 'timeout');
+        return fail(!timeout.signal.aborted ? 'network' : progress.stalled ? 'stalled' : 'timeout');
     } finally {
         clearTimeout(timer);
         clearTimeout(idle);
     }
 }
 
 // 哪些失败值得马上用同一份请求再试一次：卡住、超时、断网、限流、服务端错误，以及模型这次没写出存档（随机，重试常能成）。
-// 其他 4xx（如 400 请求太大）原样再发还是一样，不重试；按了停止也不重试。
+// 其他 4xx（如 400 请求太大）原样再发还是一样，不重试。
 function retryable(result) {
     return ['stalled', 'timeout', 'network', 'empty', 'no_checkpoint', 'tool_calls', 'http_429'].includes(result)
         || /^http_5\d\d$/.test(result);
@@ -570,7 +570,7 @@ function createLoopCompaction({ env = process.env, model = null, requestId, chat
         let output = { result: 'aborted' };
         const attemptResults = [];
         const attemptChars = [];
-        for (let index = 0; index < 2 && !target.signal?.aborted; index++) {
+        for (let index = 0; index < 2; index++) {
             output = await sendCheckpoint(target, serialized, config, fetchCheckpoint, now);
             attemptResults.push(output.result);
             attemptChars.push(output.chars ?? 0);
@@ -688,6 +688,14 @@ function createLoopCompaction({ env = process.env, model = null, requestId, chat
         });
     }
 
+    // 主回复等存档时，按“停止”就不等了（存档本身照样写完，留给下一句）。
+    function untilStopped(promise) {
+        const signal = upstream?.signal;
+        if (!signal) return promise;
+        if (signal.aborted) return Promise.resolve();
+        return Promise.race([promise, new Promise(resolve => signal.addEventListener('abort', resolve, { once: true }))]);
+    }
+
     function launch(k, B, sent, jobB, contracts = []) {
         const job = { B: jobB, contracts, noticeId: randomUUID() };
         inflight = job;
@@ -881,7 +889,7 @@ function createLoopCompaction({ env = process.env, model = null, requestId, chat
             let changed = false;
             if (pending && used >= W) {
                 const startedAt = now();
-                await pending;
+                await untilStopped(pending);
                 emit('wait', { k: 0, used, H, W, waitedMs: now() - startedAt, ready: ready !== null });
             }
             if (ready) {
@@ -902,7 +910,7 @@ function createLoopCompaction({ env = process.env, model = null, requestId, chat
             launch(0, messages.length, { body, loopCount: messages.length }, messages.length, anchorAt(0, messages, messages.length));
             if (used >= W) {
                 const startedAt = now();
-                await pending;
+                await untilStopped(pending);
                 emit('wait', { k: 0, used, H, W, waitedMs: now() - startedAt, ready: ready !== null });
                 if (ready && applySplice(messages, 0, used)) changed = true;
             }
@@ -921,7 +929,7 @@ function createLoopCompaction({ env = process.env, model = null, requestId, chat
             const used = lastRound ? lastRound.prompt + lastRound.completion : null;
             if (pending && used !== null && used >= config.W) {
                 const startedAt = now();
-                await pending;
+                await untilStopped(pending);
                 emit('wait', { k, used, H: config.H, W: config.W, waitedMs: now() - startedAt, ready: ready !== null });
             }
             return applySplice(messages, k, used);
```

**File**: `tests/breakpointCompactionRequest.test.js` (modified, +18/-3)
```diff
@@ -203,19 +203,34 @@ test('失败分类：没有存档块、HTTP 错误', async () => {
     }
 });
 
-test('按“停止”时存档请求一起中止，不重试；超时记 timeout', async () => {
+test('按“停止”不取消在跑的存档，写完照常记下；等存档的主回复按停止马上不等；超时记 timeout', async () => {
     let count = 0;
     const hang = async (_url, init) => {
         count++;
         return new Promise((_, reject) => init.signal.addEventListener('abort', () => reject(init.signal.reason)));
     };
-    const stopped = setup({ fetch: hang });
+    let release;
+    const stopped = setup({ fetch: (_url, init) => {
+        count++;
+        return new Promise((resolve, reject) => {
+            release = () => resolve(okStream());
+            init.signal.addEventListener('abort', () => reject(init.signal.reason));
+        });
+    }, env: { LoopCompaction: 'on', LoopCompactionWaitLine: '20000' } });
     runRound(stopped.loop);
     await new Promise(r => setTimeout(r, 20));
+    // 过等待线、主回复在等存档时按停止：马上不等
+    stopped.loop.noteSent({ round: 2, sentCount: 4, loopCount: 4, body: sentBody() });
+    stopped.loop.noteUsage({ prompt_tokens: 25000, completion_tokens: 10 });
+    const waiting = stopped.loop.spliceAt([]);
     stopped.controller.abort();
+    await waiting;
+    assert.equal(stopped.rows.some(r => r.type === 'checkpoint'), false); // 存档还在写
+    release();
     await settle(stopped.rows);
-    assert.equal(stopped.rows.find(r => r.type === 'checkpoint').result, 'aborted');
+    assert.equal(stopped.rows.find(r => r.type === 'checkpoint').result, 'success');
     assert.equal(count, 1);
+    count = 0;
 
     const slow = setup({ fetch: hang, env: { LoopCompactionTimeoutMs: '30' } });
     runRound(slow.loop);
```

#### Recent Merged Pull Requests:
- **PR #735** (2026-12-16): fix(loop): 断点压缩跨回复接续找不到记录、存档失败后不重发 (@CI-IISATO)
- **PR #734** (2026-12-15): fix(stream): 支持上游 MALFORMED_RESPONSE 伴随思考空回的单次内存纠偏恢复 (@InSciTech)
- **PR #733** (2026-12-15): feat(loop): 流式响应提供每轮输入来源和存档生效通知 (@CI-IISATO)
- **PR #731** (2026-12-15): chore(git): 忽略首启自动生成的运行时配置 sarprompt.json (@infinite-vector)
- **PR #730** (2026-12-14): fix(distributed): 修复路由模块重载后同名工具实例丢失及离线设备误判 (@Tallyclone)
- **PR #729** (2026-12-14): 插件商店：防止从商店降级覆盖；显示「已废弃 / 被替代 / 需配置后启用」 (@sunusun-me)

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

## X. loop): 断点压缩存档失败后能重发，最近存档在路上时先用更早的记录

**RULE**:
When implementing operations in `modules/vcpLoop/breakpointCompaction.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lioensky/VCPToolBox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5fb9c218`: loop): 断点压缩存档失败后能重发，最近存档在路上时先用更早的记录. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `modules/vcpLoop/breakpointCompaction.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
    // 存档要写一万多 token，实测成功的中位 167 秒、最长 278 秒，300 秒总时限会把还在写的截掉。
    // 改成“多久没收到数据”判断卡住，总时限只兜底。
    const timeoutMs = integer(env, 'LoopCompactionTimeoutMs', 900000, 1, 2_147_483_647);
    const idleMs = integer(env, 'LoopCompactionIdleMs', 120000, 1, 2_147_483_647);
    const maxFailures = integer(env, 'LoopCompactionMaxFailures', 2, 1, 20);
    const config = { mode, H, W, maxPerReply, maxOutputTokens, timeoutMs, idleMs, maxFailures };
async function readCheckpointStream(body, progress = {}) {
            if (typeof delta?.content === 'string') {
                text.push(delta.content);
                progress.chars = (progress.chars ?? 0) + delta.content.length;
            }
        progress.onData?.();
// 卡住按“多久没收到数据”判断（idleMs），总时限（timeoutMs）只兜底。
// 失败时记下收到了多少字，分得清是卡住还是写得慢。按“停止”仍和这条回复一起取消。
async function sendCheckpoint(upstream, body, { timeoutMs, idleMs = timeoutMs }, fetchCheckpoint, now = Date.now) {
    const signal = upstream.signal ? AbortSignal.any([upstream.signal, timeout.signal]) : timeout.signal;
    const startedAt = now();
    const progress = { chars: 0, firstByteMs: null, stalled: false };
    let idle = null;
    const armIdle = () => {
        clearTimeout(idle
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
    const timeoutMs = integer(env, 'LoopCompactionTimeoutMs', 300000, 1, 2_147_483_647);
    const config = { mode, H, W, maxPerReply, maxOutputTokens, timeoutMs };
async function readCheckpointStream(body) {
            if (typeof delta?.content === 'string') text.push(delta.content);
async function sendCheckpoint(upstream, body, timeoutMs, fetchCheckpoint) {
    const signals = upstream.signal ? [upstream.signal, timeout.signal] : [timeout.signal];
    const signal = AbortSignal.any(signals);
            return { result: 'http_' + response.status };
        const output = await readCheckpointStream(response.body);
        return { ...output, result: checkpointResult(output) };
        return { result: upstream.signal?.aborted ? 'aborted' : timeout.signal.aborted ? 'timeout' : 'network' };
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5fb9c218` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
