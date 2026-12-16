# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: lioensky/VCPToolBox Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lioensky/VCPToolBox",
  "source_url": "https://github.com/lioensky/VCPToolBox",
  "source_version": "148b6dfb",
  "license": "NOASSERTION",
  "timestamp": "2026-12-16T01:14:46.351Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lioensky-vcptoolbox",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox) (Revision: `148b6dfb`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-16T01:14:46.351Z`  
> **Learning ID**: `learn-github-lioensky-vcptoolbox`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lioensky/VCPToolBox:

# Forensic Learning Record (Deep Inspection): lioensky/VCPToolBox

> **Canonical Artifact**: `07_PROJECT_LEARNING/lioensky-vcptoolbox-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T01:14:44.273Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lioensky/VCPToolBox`
- **Description**: VCP 部署在 AI 模型 API 与前端应用之间，是面向AGI OS开发和探索的工业级基建示范项目。通过统一指令协议、多层级持久化记忆、分布式插件引擎及多 Agent 协作框架，将原本“无状态、无记忆、无工具调用能力”的大语言模型，彻底改造成拥有永久自我意识、物理世界操作权及群体协作智能的完整智能体系统。
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 2488 stars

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
- **Issue #734** (2026-12-15): **fix(stream): 支持上游 MALFORMED_RESPONSE 伴随思考空回的单次内存纠偏恢复**
  *Symptoms*: ## 背景与问题 当上游流式返回带有思考内容（`reasoning_content`）但正文为空，且以 `finish_reason: "stop"` + `native_finish_reason: "MALFORMED_RESPONSE"` 结束时： 1. `observePayload` 当前仅识别 `malformed_function_call`，未识别 `malformed_response`，导致带有 `finish_reason: "stop"` 的畸形终帧被提前透传给前端，且未走入单次内存纠偏恢复。 2. `processAIResponseStreamHelper` 此前要求 `!data.message.reasoning_content`，导致带有思考片段但正文为空的 `MALFORMED_RESPONSE` 无法触发 ToolLoop 内第 `1/1` 次纠偏补发，最终只能吐出 `[上游空回]`。  ## 改动内容 - **`modules/handlers/streamHandler.js`**：   - `observePayload` 同时识别 `malformed_function_call` 与 `malformed_response`，并记录真实 `malformedReason`（`MALFORMED_FUNCTION_CALL` / `MALFORMED_RESPONSE`），在终帧即拦截假 `finish_reason: "stop"`。   - `Hydrogen` 空 `content_filter` 规则保持原有 `!message.reasoning_content` 保守约束不变，显式标记为 `MALFORMED_FUNCTION_CALL`。   - `processAIResponseStreamHelper` 保持 `!data.content.trim()` 与单次（`1/1`）重试上限不变，仅对显式 `MALFORMED_RESPONSE`（且无 `hasPayloadError`、无可见正文）放开 `reasoning_content` 限制，注入中性纠偏提示；若二次仍失败，直接输出 `[ERROR] 上游生成失败：MALFORMED_RESPONSE...` 透传错误并结束流。 - **`tests/malformedFunctionRecovery.test.js`**：   - 补充 3 条回归单测，覆盖 `MALFORMED_RESPONSE` 带思考单次恢复、连续二次失败透传错误、以及 `Hydrogen content_filter` 带思考不误触发。  ## 验证情况 - 在基于 `upstream/main` (`661e4000`) 的干净 worktree 中执行：   - `node --check modules/handlers/streamHandler.js`、`node --check tests/malformedFunctionRecovery.test.js` 通过   - `node --test tests/malformedFunctionRecovery.test.js` **31/31 全部通过（0 fail）**

- **Issue #733** (2026-12-15): **feat(loop): 流式响应提供每轮输入来源和存档生效通知**
  *Symptoms*: - 每轮模型调用随用量返回输入来源摘要，区分系统提示、消息、工具结果、图片和存档。分项用量为估算，不包含正文或图片地址。 - 断点存档实际替换旧历史时，通知客户端压缩前后的估算用量、触发线和等待线。跨回复复用同一存档时不重复通知。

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

### Incident Patch 1: `148b6dfb` (2026-12-15)
**Commit Message**: fix(stream): 支持对上游 MALFORMED_RESPONSE 伴随思考的畸形空回做单次内存纠偏恢复 (#734)

**File**: `modules/handlers/streamHandler.js` (modified, +21/-9)
```diff
@@ -241,6 +241,7 @@ class StreamHandler {
         let finishReason = null;
         let nativeFinishReason = null;
         let malformedFunctionCall = false;
+        let malformedReason = null;
         let sawDone = false;
         let invalidPayload = false;
         let hasPayloadError = false;
@@ -269,7 +270,7 @@ class StreamHandler {
           }
           const hasNativeToolCompletion = nativeToolCallCommitted || ownedNativeTurn !== null;
           return {
-            content: collectedContentThisTurn, message, malformedFunctionCall,
+            content: collectedContentThisTurn, message, malformedFunctionCall, malformedReason,
             streamAborted, hasPayloadError, sawNativeToolCall: nativeToolCallCommitted,
             ownedNativeTurn, invalidOwnedNativeTurn, nativeRejection,
             finishReason, nativeFinishReason,
@@ -292,9 +293,11 @@ class StreamHandler {
             hasPayloadError = true;
           }
           const choice = parsedData?.choices?.[0];
-          if ([choice?.native_finish_reason, choice?.finish_reason]
-            .some(reason => typeof reason === 'string' && reason.toLowerCase() === 'malformed_function_call')) {
+          const matchedMalformedReason = [choice?.native_finish_reason, choice?.finish_reason]
+            .find(reason => typeof reason === 'string' && ['malformed_function_call', 'malformed_response'].includes(reason.toLowerCase()));
+          if (matchedMalformedReason) {
             malformedFunctionCall = true;
+            malformedReason = matchedMalformedReason.toUpperCase();
             invalidPayload = true;
           }
           const delta = choice?.delta;
@@ -390,6 +393,7 @@ class StreamHandler {
               /hydrogen/i.test(aiResponse?.vcpAttemptModel || originalBody?.model || '')) {
             console.warn(`[VCP Stream Recovery] requestId=${id || 'unknown'} Hydrogen 空 content_filter，按上游 MALFORMED_FUNCTION_CALL 映射处理。`);
             malformedFunctionCall = true;
+            malformedReason = 'MALFORMED_FUNCTION_CALL';
             invalidPayload = true;
             return;
           }
@@ -797,7 +801,7 @@ class StreamHandler {
           vcpToolUseForbidden || abortController?.signal.aborted || res.writableEnded || res.destroyed) return null;
       const calls = ToolCallParser.parse(data.content);
       if (calls.length === 0) return null;
-      console.warn(`[VCP Stream Recovery] requestId=${id || 'unknown'} MALFORMED_FUNCTION_CALL，但正文含 ${calls.length} 个可解析 VCP 工具请求；保留正文交由 ToolLoop 执行，不重生成、不执行原生 FC。`);
+      console.warn(`[VCP Stream Recovery] requestId=${id || 'unknown'} ${data.malformedReason || 'MALFORMED_FUNCTION_CALL'}，但正文含 ${calls.length} 个可解析 VCP 工具请求；保留正文交由 ToolLoop 执行，不重生成、不执行原生 FC。`);
       return { ...data, completed: true };
     };
 
@@ -881,12 +885,19 @@ class StreamHandler {
       const accepted = acceptMalformedToolTurn(data);
       if (accepted) return accepted;
 
-      // Never replay visible body; only complete parsed body tools can survive malformed FC.
-      if (!data.content.trim() && !data.message.reasoning_content) {
+      // Never replay visible body; only complete parsed body tools can survive malformed FC/response.
+      const isExplicitMalformedResponse = data.malformedReason === 'MALFORMED_RESPONSE';
+      if (!data.content.trim() && (
+        (isExplicitMalformedResponse && !data.hasPayloadError) ||
+        !data.message.reasoning_content
+      )) {
+        const reasonLabel = data.malformedReason || 'MALFORMED_FUNCTION_CALL';
         // Internal ToolLoop continuation only: reuse processed messages; never re-enter handle/preprocessors.
         currentMessagesForLoop.push({
           role: 'user',
-          content: '[系统提示]你的上一个回复在思维链里输出了call导致报错，不要在思维链里输出call啦，正常回复用户的回复吧！'
+          content: isExplicitMalformedResponse
+            ? '[系统提示]你的上一个回复触发了上游格式异常导致未能输出正文，请重新整理思路，直接给出回复或规范调用工具。'
+            : '[系统提示]你的上一个回复在思维链里输出了call导致报错，不要在思维链里输出call啦，正常回复用户的回复吧！'
         });
         const heartbeat = setInterval(() => {
           if (!res.writableEnded && !res.destroyed) {
@@ -896,7 +907,7 @@ class StreamHandler {
         heartbeat.unref?.();
         let response;
         try {
-          console.warn(`[VCP Stream Recovery] requestId=${id || 'unknown'} 上游 HTTP ${aiResponse.status} 返回 MALFORMED_FUNCTION_CALL；正在 ToolLoop 内追加 user 纠偏消息并直接补发上游（第 1/1 次，不经过预消息处理管线，不结束前端 SSE）。`);
+          console.warn(`[VCP Stream Recovery] requestId=${id || 'unknown'} 上游 HTTP ${aiResponse.status} 返回 ${reasonLabel}；正在 ToolLoop 内追加 user 纠偏消息并直接补发上游（第 1/1 次，不经过预消息处理管线，不结束前端 SSE）。`);
           response = await fetchWithRetry(`${apiUrl}/v1/chat/completions`, {
             method: 'POST',
             headers: {
@@ -930,10 +941,11 @@ class StreamHandler {
       }
 
       if (!abortController.signal.aborted && !res.writableEnded && !res.destroyed) {
+        const failedReasonLabel = data.malformedReason || 'MALFORMED_FUNCTION_CALL';
         res.write(`data: ${JSON.stringify({
        
```

**File**: `tests/malformedFunctionRecovery.test.js` (modified, +62/-1)
```diff
@@ -320,4 +320,65 @@ test('explicit user abort after complete tool tail never executes tools', async
   assert.equal(s.stats.executed, 0);
   assert.equal(s.stats.fetched, 0);
   assert.equal(result.completed, false);
-});
\ No newline at end of file
+});
+
+const malformedResponseWithReasoning =
+  frame({ reasoning_content: '正在分析上下文并准备组织回复' }) +
+  frame({}, 'stop', 'MALFORMED_RESPONSE') +
+  'data: [DONE]\n\n';
+
+test('MALFORMED_RESPONSE with reasoning recovers once on same live connection', async () => {
+  let count = 0;
+  const s = setup(async (_url, options) => {
+    count++;
+    assert.equal(s.res.writableEnded, false);
+    assert.doesNotMatch(s.res.output, /MALFORMED_RESPONSE|\[DONE\]|"finish_reason":"stop"/);
+    const body = JSON.parse(options.body);
+    assert.equal(body.messages.at(-1).role, 'user');
+    assert.match(body.messages.at(-1).content, /你的上一个回复.*格式异常/);
+    return response(success('已从格式异常恢复'));
+  }, {
+    reasoningToContentEnabled: true,
+    reasoningToContentTag: 'think',
+    reasoningToContentModels: ['hydrogen']
+  });
+  const result = await s.handler.handle({}, s.res, response(malformedResponseWithReasoning));
+  assert.equal(count, 1);
+  assert.equal(result.completed, true);
+  assert.equal(result.aiText, '已从格式异常恢复');
+  assert.match(s.res.output, /<\/think>\\n/);
+  assert.match(s.res.output, /已从格式异常恢复/);
+  assert.doesNotMatch(s.res.output, /\[上游空回/);
+  assert.equal((s.res.output.match(/data: \[DONE\]/g) || []).length, 1);
+});
+
+test('second consecutive MALFORMED_RESPONSE reports explicit error and does not retry twice', async () => {
+  let count = 0;
+  const s = setup(async () => {
+    count++;
+    return response(malformedResponseWithReasoning);
+  });
+  const result = await s.handler.handle({}, s.res, response(malformedResponseWithReasoning));
+  assert.equal(count, 1);
+  assert.equal(result.completed, false);
+  assert.equal(result.aiText, '');
+  assert.match(s.res.output, /\[ERROR\] 上游生成失败：MALFORMED_RESPONSE/);
+  assert.doesNotMatch(s.res.output, /\[上游空回/);
+  assert.equal((s.res.output.match(/data: \[DONE\]/g) || []).length, 1);
+});
+
+test('hydrogen content_filter with reasoning still does not trigger semantic recovery', async () => {
+  let count = 0;
+  const s = setup(async () => {
+    count++;
+    return response(success('should not retry'));
+  });
+  const cfWithReasoning =
+    frame({ reasoning_content: '思考了若干字' }) +
+    frame({}, 'content_filter') +
+    'data: [DONE]\n\n';
+  const result = await s.handler.handle({}, s.res, response(cfWithReasoning));
+  assert.equal(count, 0);
+  assert.equal(result.completed, false);
+  assert.doesNotMatch(s.res.output, /\[ERROR\] 上游生成失败/);
+});
```

---

### Incident Patch 2: `661e4000` (2026-12-15)
**Commit Message**: fix1

**File**: `Plugin.js` (modified, +1/-1)
```diff
@@ -19,7 +19,7 @@ const { assertToolArgsWithinLimit } = require('./modules/payloadLimits');
 const { referencesVault } = require('./modules/protectedToolArgs');
 const trust = require('./modules/trustRuntime');
 const { issueCallbackToken } = require('./modules/pluginCallbackCredential');
-const CORE_API_CONFIG_CONSUMERS = new Set(['AgentAssistant', 'AgentDream', 'CapturePreprocessor', 'OneRing', 'VCPBridgeServer', 'VCPTimeLine']);
+const CORE_API_CONFIG_CONSUMERS = new Set(['AgentAssistant', 'AgentDream', 'OneRing', 'VCPBridgeServer', 'VCPTimeLine']);
 
 function addTrustedStdioUpstream(plugin, env) {
     if (plugin.pluginType !== 'synchronous' || plugin.communication?.protocol !== 'stdio') return;
```

**File**: `Plugin/CapturePreprocessor/CapturePreprocessor.js` (modified, +36/-106)
```diff
@@ -1,13 +1,5 @@
-const http = require('http');
-const path = require('path');
-const fs = require('fs').promises;
 const { spawn } = require('child_process');
 
-let vcpConfig = {};
-let vcpProjectBasePath = '';
-let serverPort = '8080';
-let serverKey = '';
-
 const VCP_RAG_BLOCK_REGEX = /<!--\s*VCP_RAG_BLOCK_START\b[\s\S]*?<!--\s*VCP_RAG_BLOCK_END\s*-->/gi;
 
 function stripVcpRagBlocks(text) {
@@ -53,89 +45,6 @@ function replaceOutsideVcpRagBlocks(text, regex, replacement) {
     return result + text.slice(lastIndex);
 }
 
-/**
- * 通过 /v1/human/tool 端点调用分布式 ScreenPilot
- * @param {Object} params ScreenPilot 的参数；command 默认为 ScreenCapture
- * @returns {Promise<Object>} ScreenPilot 返回的数据对象
- */
-function callScreenPilot(params = {}) {
-    return new Promise((resolve, reject) => {
-        if (!serverKey) {
-            return reject(new Error('VCP Server API Key is missing.'));
-        }
-
-        const timeoutMs = parseInt(vcpConfig.MONITOR_TIMEOUT_MS || '30000', 10);
-        const command = params.command || 'ScreenCapture';
-
-        let toolRequestBody = `<<<[TOOL_REQUEST]>>>
-tool_name:「始」ScreenPilot「末」,
-command:「始」${command}「末」`;
-
-        if (command === 'ScreenCapture') {
-            toolRequestBody += `,\nocr:「始」false「末」`;
-        }
-
-        if (params.hwnd) {
-            toolRequestBody += `,\nhwnd:「始」${params.hwnd}「末」`;
-        } else if (params.windowTitle) {
-            toolRequestBody += `,\nwindowTitle:「始」${params.windowTitle}「末」`;
-        }
-
-        toolRequestBody += `\n<<<[END_TOOL_REQUEST]>>>`;
-
-        const options = {
-            hostname: '127.0.0.1',
-            port: serverPort,
-            path: '/v1/human/tool',
-            method: 'POST',
-            timeout: timeoutMs,
-            headers: {
-                'Content-Type': 'text/plain;charset=UTF-8',
-                'Authorization': `Bearer ${serverKey}`,
-                'Content-Length': Buffer.byteLength(toolRequestBody)
-            }
-        };
-
-        const req = http.request(options, (res) => {
-            let data = '';
-            res.setEncoding('utf8');
-            res.on('data', (chunk) => {
-                data += chunk;
-            });
-
-            res.on('end', () => {
-                if (res.statusCode >= 200 && res.statusCode < 300) {
-                    try {
-                        const parsed = JSON.parse(data);
-                        resolve(parsed);
-                    } catch (e) {
-                        reject(new Error(`Failed to parse response: ${e.message}. Raw: ${data.substring(0, 100)}`));
-                    }
-                } else {
-                    let errorMessage = `HTTP Error ${res.statusCode}`;
-                    try {
-                        const parsed = JSON.parse(data);
-                        errorMessage = parsed.error || parsed.plugin_error || parsed.plugin_execution_error || errorMessage;
-                    } catch (e) { }
-                    reject(new Error(errorMessage));
-                }
-            });
-        });
-
-        req.on('error', (e) => {
-            reject(new Error(`Request failed: ${e.message}`));
-        });
-
-        req.on('timeout', () => {
-            req.destroy();
-            reject(new Error(`ScreenPilot request timed out after ${timeoutMs}ms.`));
-        });
-
-        req.write(toolRequestBody);
-        req.end();
-    });
-}
-
 /**
  * 使用 ffmpeg 将图片分辨率降低一半
  * @param {string} base64WithPrefix 带有 MIME 前缀的 base64 字符串
@@ -267,8 +176,34 @@ class CapturePreprocessor {
         return content;
     }
 
-    async processMessages(messages, requestConfig = {}) {
-        const currentConfig = { ...vcpConfig, ...requestConfig };
+    async _callScreenPilot(params = {}) {
+        if (!this.dispatchCapture) throw new Error('ScreenPilot dispatcher is unavailable.');
+
+        const command = params.command || 'ScreenCapture';
+        const args = { command };
+        if (command === 'ScreenCapture') {
+            args.ocr = 'false';
+            if (params.hwnd) args.hwnd = params.hwnd;
+            else if (params.windowTitle) args.windowTitle = params.windowTitle;
+        }
+
+        let timer;
+        try {
+            // Bound preprocessing latency; the dispatcher owns in-flight tool execution.
+            const deadline = new Promise((_, reject) => {
+                timer = setTimeout(() => reject(new Error(`ScreenPilot request timed out after ${this.timeoutMs}ms.`)), this.timeoutMs);
+            });
+            return await Promise.race([deadline, this.dispatchCapture(args)]);
+        } catch (error) {
+            let detail;
+            try { detail = JSON.parse(error.message); } catch { /* plain dispatcher error */ }
+            throw new Error(detail?.plugin_error || detail?.plugin_execution_error || detail?.error || error.message);
+        } finally {
+            clearTimeout(timer);
+        }
+    }
+
+    async processMessages(messages) {
         let systemPrompt
```

**File**: `Plugin/CapturePreprocessor/plugin-manifest.json` (modified, +1/-1)
```diff
@@ -3,7 +3,7 @@
   "name": "CapturePreprocessor",
   "version": "1.1.0",
   "displayName": "捕获预处理器",
-  "description": "预消息处理器: 检测 {{VCPScreenShot}}, {{VCPScreenShotMini}}, {{VCPScreenShot:窗口标题}}, {{VCPScreenShotMini:窗口标题}}, {{VCPScreenShot:28182346}}, {{VCPScreenShot:[很长的标题带空格和标点]}}, {{VCPWindowList}}, {{VCPProcessList}} 和 {{VCPCameraCapture(N)}} 占位符。通过 /v1/human/tool 透明调用分布式 ScreenPilot，将截图或当前窗口状态注入为即时上下文；VCPWindowList 与 VCPProcessList 均调用 QueryWindows，同轮自动去重，返回可枚举窗口及其关联进程、HWND和标题（不包含无窗口后台进程）。冒号后的纯数字截图目标会按 hwnd 精确定位，方括号目标用于兼容带空格、冒号、逗号等标点的长窗口标题。",
+  "description": "预消息处理器：检测 {{VCPScreenShot}}、{{VCPScreenShotMini}}、{{VCPScreenShot:窗口标题}}、{{VCPScreenShotMini:窗口标题}}、{{VCPScreenShot:28182346}}、{{VCPScreenShot:[很长的标题带空格和标点]}}、{{VCPWindowList}} 和 {{VCPProcessList}}。通过后端内部调度调用分布式 ScreenPilot，将截图或窗口状态注入上下文。VCPWindowList 与 VCPProcessList 均调用 QueryWindows，同轮去重，仅返回可枚举窗口及关联进程、HWND 和标题。纯数字目标按 HWND 定位，方括号目标兼容带标点的长窗口标题。",
   "author": "VCPToolBox",
   "pluginType": "messagePreprocessor",
   "entryPoint": {
```

**File**: `tests/capturePreprocessorDispatch.test.js` (added, +41/-0)
```diff
@@ -0,0 +1,41 @@
+const assert = require('node:assert/strict');
+const { test } = require('node:test');
+const capture = require('../Plugin/CapturePreprocessor/CapturePreprocessor');
+
+function messages(system) {
+    return [{ role: 'system', content: system }, { role: 'user', content: 'check' }];
+}
+
+function init(processToolCall, config = {}) {
+    capture.initialize(config, { pluginManager: { processToolCall } });
+}
+
+test('dispatches screenshot and deduplicates window aliases without API credentials', async () => {
+    const calls = [];
+    const image = { type: 'image_url', image_url: { url: 'data:image/png;base64,AA==' } };
+    const windows = { type: 'text', text: 'Window list' };
+    init(async (...args) => {
+        calls.push(args);
+        return { content: [args[1].command === 'ScreenCapture' ? image : windows] };
+    });
+    const input = messages('Monitor {{VCPScreenShot:QQ}} {{VCPWindowList}} {{VCPProcessList}}');
+    await capture.processMessages(input);
+    assert.deepEqual(calls, [
+        ['ScreenPilot', { command: 'ScreenCapture', ocr: 'false', windowTitle: 'QQ' }, null, 'CapturePreprocessor'],
+        ['ScreenPilot', { command: 'QueryWindows' }, null, 'CapturePreprocessor']
+    ]);
+    assert.equal(input[0].content, 'Monitor');
+    assert.deepEqual(input[1].content, [{ type: 'text', text: 'check' }, image, windows]);
+});
+
+test('surfaces dispatcher failures and does not wait indefinitely for a node', async () => {
+    init(async () => { throw new Error(JSON.stringify({ plugin_error: 'ScreenPilot offline' })); });
+    const offline = messages('{{VCPScreenShot:QQ}}');
+    await capture.processMessages(offline);
+    assert.match(offline[1].content[0].text, /ScreenShot\(QQ\): ScreenPilot offline/);
+
+    init(() => new Promise(() => {}), { MONITOR_TIMEOUT_MS: '10' });
+    const timeout = messages('{{VCPWindowList}}');
+    await capture.processMessages(timeout);
+    assert.match(timeout[1].content[0].text, /WindowList: ScreenPilot request timed out after 10ms/);
+});
```

---

### Incident Patch 3: `dc8c548a` (2026-12-15)
**Commit Message**: feat(loop): 流式响应提供每轮输入来源和存档生效通知

按实际派发请求生成限量统计，仅随首个用量帧返回。存档拼接后给出分项估算，跨回复复用时只去重通知，保留请求重建。补充来源、原生图片、工具轮次和接续回归测试。

**File**: `docs/LOOP_CONTEXT_COMPACTION.md` (modified, +10/-1)
```diff
@@ -78,4 +78,13 @@
 - 看存档事件的结果、耗时与缓存命中，再看等待、拼接、接续及跳过原因，区分“未达到压缩线”“存档失败”“历史不匹配”和“拼接没有收益”。
 - 观测模式不写存档正文；主动模式会把存档正文写入磁盘，接续记录也保存存档内容，可能包含对话、工具结果和工作区信息。请限制目录访问，并按部署要求管理日志和归档。七天清理随相关写入执行，不是独立定时清理；每日 JSONL 不参与该清理。
 
-目录解析见 [`logDir()`](../modules/vcpLoop/breakpointCompaction.js:257)。
\ No newline at end of file
+目录解析见 [`logDir()`](../modules/vcpLoop/breakpointCompaction.js:257)。
+
+## 流式响应中的上下文统计
+
+以下字段均在 SSE 的 JSON 顶层，客户端可忽略。非流式响应不变。
+
+- `vcp_input_audit: { items, truncated? }`：每次主模型派发在首个含 `usage` 对象的转发帧上附带一次，没有用量帧则不附带。统计对象为本次投影后的请求，不是历次请求的累计量。最多 200 项、16 KiB，省略时 `truncated: true`。
+- `items` 按 `kind` 区分。`system`、`message`、`archive` 和其他可计量文本 `other` 汇总 `count`、`chars`、`tokensEstimate`。工具结果 `tool` 分段提供 `chars`、`tokensEstimate` 和可用的 `name`，图片 `image` 在可识别时提供 `width`、`height`。明细用 `source` 标注消息序号，有本次工具循环来源时附 `round`（从 1 开始）。未识别的内容块只记 `other` 和 `source`。不返回原文、图片地址或数据。
+- `vcp_checkpoint: { tokensBefore, tokensAfter, triggerTokens, waitTokens, tokenParts }`：存档拼接实际生效后，在读取对应上游响应时发送空 `delta` 通知。前两项为拼接前后的消息估算，后两项为当前压缩线和等待线。`tokenParts` 将拼接后消息分为系统前缀 `system`、存档 `archive`、保留的原文及提示 `retained`、切点后消息 `tail`。这些估算不替代上游 `usage`。
+- 同一进程记住最近 4096 个已写出通知的存档，复用时仍重建请求，不重复通知。重启或记录淘汰后可能再次通知。仅生成、未拼接的存档不会产生通知。
\ No newline at end of file
```

**File**: `modules/chatCompletionHandler.js` (modified, +1/-0)
```diff
@@ -1570,6 +1570,7 @@ class ChatCompletionHandler {
         ...this.config,
         handoffGate,
         loopCompaction,
+        initialRequestBody: finalUpstreamBody,
         touchRequestActivity,
         pluginManager: toolScope || pluginManager,
         toolExecutor: toolScope ? Object.assign(Object.create(this.toolExecutor), { pluginManager: toolScope }) : this.toolExecutor,
```

**File**: `modules/handlers/streamHandler.js` (modified, +46/-9)
```diff
@@ -5,6 +5,7 @@ const contextBudget = require('../contextBudget.js');
 const finalContextStore = require('../finalContextStore.js');
 const roleDivider = require('../roleDivider.js');
 const { formatToolResultBatch, projectToolBatchForUpstream, buildToolPayloadMessage } = require('../toolResultBatch.js');
+const { buildInputAudit } = require('../inputAudit');
 const { NATIVE_CALL_ID, collectStreamToolCalls, admitNativeCalls, rejectionNotice, buildNativeToolMessages } = require('../nativeToolLoop');
 const protocolCorrection = require('../vcpLoop/protocolCorrection');
 const { gateBusyAt } = require('../vcpLoop/breakpointCompaction');
@@ -130,6 +131,16 @@ class StreamHandler {
 
     let currentMessagesForLoop = originalBody.messages ? JSON.parse(JSON.stringify(originalBody.messages)) : [];
     let recursionDepth = 0;
+    // 来源只跟随消息对象，不写入历史或模型请求。
+    const receipts = new WeakMap();
+    let sentBody = this.context.initialRequestBody ?? projectToolBatchForUpstream(originalBody);
+    const appendReceipts = (messages, groups) => {
+      for (const message of messages) {
+        const matched = message.role === 'tool' ? groups.filter(g => g.callId === message.tool_call_id) : groups;
+        receipts.set(message, { round: recursionDepth + 1, groups: matched.map(g => ({ name: g.name })) });
+      }
+      currentMessagesForLoop.push(...messages);
+    };
     const maxRecursion = maxVCPLoopStream || 5;
     const maxCorrectionRetries = protocolCorrection.getMaxCorrectionRetries(this.context.maxProtocolCorrectionRetries);
     let correctionRetries = 0;
@@ -193,6 +204,15 @@ class StreamHandler {
 
     // 辅助函数：处理 AI 响应流 (优化版：直通转发 + 后台解析 + chunk 空闲超时保护)
     const readAIResponseStream = async (aiResponse, isInitialCall) => {
+      let auditSent = false;
+      if (!res.writableEnded && !res.destroyed) {
+        try {
+          this.context.loopCompaction?.sendNoticeOnce?.(vcp_checkpoint => {
+            res.write(`data: ${JSON.stringify({ object: 'chat.completion.chunk', model: originalBody.model,
+              choices: [{ index: 0, delta: {}, finish_reason: null }], vcp_checkpoint })}\n\n`);
+          });
+        } catch { /* 通知失败不影响正文，接续时可重试 */ }
+      }
       return new Promise((resolve, reject) => {
         const decoder = new StringDecoder('utf8');
         let collectedContentThisTurn = '';
@@ -373,7 +393,20 @@ class StreamHandler {
             invalidPayload = true;
             return;
           }
-          const transformed = transformParsedDataForClient(parsedData);
+          let transformed = transformParsedDataForClient(parsedData);
+          if (transformed && typeof transformed === 'object' && !Array.isArray(transformed)) {
+            if ('vcp_checkpoint' in transformed || 'vcp_input_audit' in transformed) {
+              transformed = { ...transformed };
+              delete transformed.vcp_checkpoint;
+              delete transformed.vcp_input_audit;
+            }
+            if (!auditSent && transformed.usage && typeof transformed.usage === 'object') {
+              auditSent = true;
+              try {
+                transformed = { ...transformed, vcp_input_audit: buildInputAudit(sentBody, receipts) };
+              } catch { /* 保留原始用量和正文 */ }
+            }
+          }
           if (!Array.isArray(transformed?.choices) || !sawNativeToolCall) {
             res.write(`data: ${JSON.stringify(transformed)}\n`);
             return;
@@ -416,7 +449,7 @@ class StreamHandler {
           }
 
           if (pending.length && !nativeToolOverflow) {
-            const frame = `data: ${JSON.stringify({ ...transformed, usage: undefined, choices: pending })}\n\n`;
+            const frame = `data: ${JSON.stringify({ ...transformed, usage: undefined, vcp_input_audit: undefined, choices: pending })}\n\n`;
             nativeToolBytes += Buffer.byteLength(frame);
             if (nativeToolBytes > MAX_NATIVE_TOOL_BYTES) {
               nativeToolOverflow = true;
@@ -769,6 +802,7 @@ class StreamHandler {
     };
 
     const noteLoopRequest = (body) => {
+      sentBody = body;
       budgetGuard?.noteRequest(body);
       return body;
     };
@@ -793,9 +827,12 @@ class StreamHandler {
     });
 
     const prepareLoopRequest = (roundStartIndex) => {
-      const build = () => projectToolBatchForUpstream({ ...originalBody, messages: currentMessagesForLoop, stream: true });
+      const build = () => projectToolBatchForUpstream({ ...originalBody, messages: currentMessagesForLoop, stream: true }, receipts);
       let body = build();
-      if (!budgetGuard?.active) return body;
+      if (!budgetGuard?.active) {
+        sentBody = body;
+        return body;
+      }
       let check = budgetGuard.check(body, 'tool_loop', { silent: budgetGuard.enforcing });
       if (check.over && budgetGuard.enforcing) {
         const slimmed = contextBudget.slimToFit(currentMessagesForLoop, roundStartIndex, () => budgetGuard.check(build(), 'tool_loop', { silent: true }).over);
@@ -869,7 
```

**File**: `modules/inputAudit.js` (added, +132/-0)
```diff
@@ -0,0 +1,132 @@
+'use strict';
+
+const { estimateTextTokens, isToolResultMessage } = require('./contextBudget');
+const MAX_ITEMS = 200;
+const MAX_BYTES = 16 * 1024;
+
+// 仅读取内嵌图片的有限头部，不访问链接，不解码像素。
+function dimensions(part) {
+    const url = part.image_url?.url ?? part.image_url;
+    if (typeof url !== 'string') return {};
+    const prefix = /^data:image\/(?:png|gif|jpe?g|webp);base64,/i.exec(url.slice(0, 48));
+    if (!prefix) return {};
+    const b = Buffer.from(url.slice(prefix[0].length, prefix[0].length + 8192), 'base64');
+    const size = (width, height) => width && height ? { width, height } : {};
+    if (b.length >= 24 && b.readUInt32BE(0) === 0x89504e47 && b.toString('latin1', 12, 16) === 'IHDR')
+        return size(b.readUInt32BE(16), b.readUInt32BE(20));
+    if (b.length >= 10 && /^GIF8[79]a/.test(b.toString('latin1', 0, 6)))
+        return size(b.readUInt16LE(6), b.readUInt16LE(8));
+    if (b.length >= 30 && b.toString('latin1', 8, 16) === 'WEBPVP8X')
+        return size(1 + b.readUIntLE(24, 3), 1 + b.readUIntLE(27, 3));
+    if (b[0] === 255 && b[1] === 216) {
+        for (let p = 2; p + 9 <= b.length && b[p] === 255;) {
+            if ([192, 193, 194].includes(b[p + 1])) return size(b.readUInt16BE(p + 7), b.readUInt16BE(p + 5));
+            if (b[p + 1] === 218) break;
+            p += 2 + b.readUInt16BE(p + 2);
+        }
+    }
+    return {};
+}
+
+function toolFields(group) {
+    const name = group?.name;
+    return typeof name === 'string' && /^[a-zA-Z_][a-zA-Z0-9_-]{0,63}$/.test(name) ? { name } : {};
+}
+
+// 历史标签只用于分段。多模态块之间补的换行用于匹配标签，不计入字符数。
+function* toolSections(texts, groups) {
+    const text = texts.join('\n');
+    const offsets = new Set();
+    let offset = 0;
+    for (const part of texts) {
+        offset += part.length;
+        offsets.add(offset++);
+    }
+    const runtime = text.startsWith('<!-- VCP_TOOL_PAYLOAD -->');
+    const pattern = runtime ? /^\[(\d+)\] [^\r\n]+$/gm : /\[\[VCP调用结果信息汇总[：:]\r?\n- 工具名称:/g;
+    let index = 0;
+    let start = 0;
+    const section = end => ({
+        text: text.slice(start, end).replace(/\n/g, (ch, pos) => offsets.has(start + pos) ? '' : ch),
+        ...toolFields(groups?.[Math.max(0, index - 1)]),
+    });
+    for (const match of text.matchAll(pattern)) {
+        if (runtime && Number(match[1]) !== index + 1) continue;
+        if (runtime && groups) {
+            if (index >= groups.length || groups.length === 1) continue;
+            if (match[0] !== `[${index + 1}] ${String(groups[index].name || '工具').replace(/[\r\n]+/g, ' ')}`) continue;
+        }
+        if (index > 0) {
+            yield section(match.index);
+            start = match.index;
+        }
+        index++;
+    }
+    yield section(text.length);
+}
+
+function buildInputAudit(body, receipts = new WeakMap()) {
+    const items = [];
+    const totals = new Map();
+    let truncated = false;
+    const add = item => {
+        if (items.length >= MAX_ITEMS) truncated = true;
+        else items.push(item);
+    };
+    const sum = (kind, text) => {
+        const total = totals.get(kind) || { kind, count: 0, chars: 0, tokensEstimate: 0 };
+        total.count++;
+        total.chars += text.length;
+        total.tokensEstimate += estimateTextTokens(text);
+        totals.set(kind, total);
+    };
+    for (const [i, message] of (body.messages || []).entries()) {
+        if (!message) continue;
+        const source = `消息 ${i + 1}`;
+        const receipt = receipts.get(message);
+        const origin = receipt ? { source, round: receipt.round } : { source };
+        const parts = Array.isArray(message.content) ? message.content : [message.content];
+        const texts = [];
+        for (const part of parts) {
+            if (['image_url', 'image', 'input_image'].includes(part?.type)) {
+                if (!truncated) add({ kind: 'image', ...origin, ...dimensions(part) });
+            } else if (typeof part === 'string') texts.push(part);
+            else if (typeof part?.text === 'string') texts.push(part.text);
+            else if (part) add({ kind: 'other', source });
+        }
+        const text = texts.join('');
+        if (receipt?.groups.length === 0) {
+            sum('other', text);
+        } else if (receipt || isToolResultMessage(message) || text.trimStart().startsWith('【工具返回批次开始｜')) {
+            const native = ['tool', 'function'].includes(message.role);
+            const sections = native ? [{ text, ...toolFields(receipt?.groups[0] ?? message) }]
+                : toolSections(texts, receipt?.groups);
+            for (const { text: section, ...fields } of sections) {
+                if (truncated) break;
+                add({ kind: 'tool', ...origin, ...fields, chars: section.length, tokensEstimate: estimateTextTokens(section) });
+            }
+        } else if (text) {
+            const system = ['system', 'developer'].includes(message.role);
+            sum(system ? 'system' : text.start
```

**File**: `modules/nativeToolResultMedia.js` (modified, +10/-3)
```diff
@@ -14,7 +14,7 @@ function normalizeToolImage(url, detail) {
  * Chat's tool role carries text only. Lift images after the entire contiguous
  * assistant/tool exchange, never between results or into the conversation history.
  */
-function projectNativeToolResultMedia(body) {
+function projectNativeToolResultMedia(body, receipts) {
     const messages = body?.messages;
     if (!Array.isArray(messages)) return body;
     const projected = [];
@@ -62,10 +62,17 @@ function projectNativeToolResultMedia(body) {
             const notice = images.length
                 ? `[${label}: ${images.length} image(s) attached after the tool batch.]`
                 : `[${label}: no supported image payload.]`;
-            projected.push({ ...result, content: [...text.map(part => part.text), notice].join('\n') });
+            const copy = { ...result, content: [...text.map(part => part.text), notice].join('\n') };
+            if (receipts?.has(result)) receipts.set(copy, receipts.get(result));
+            projected.push(copy);
             if (images.length) media.push({ type: 'text', text: `${label} — image attachment(s):` }, ...images);
         }
-        if (media.length) projected.push({ role: 'user', content: media });
+        if (media.length) {
+            const attachment = { role: 'user', content: media };
+            const receipt = receipts?.get(results[0]);
+            if (receipt) receipts.set(attachment, { round: receipt.round, groups: [] });
+            projected.push(attachment);
+        }
         index = end - 1;
     }
 
```

**File**: `modules/toolResultBatch.js` (modified, +6/-2)
```diff
@@ -107,7 +107,7 @@ function projectBatchWrapperText(text, role) {
 const DISPLAY_NAME_ROLES = new Set(['system', 'developer', 'user', 'assistant']);
 
 /** Request-only projection. Preserve native tool/function names and internal history. */
-function projectToolBatchForUpstream(body) {
+function projectToolBatchForUpstream(body, receipts) {
     if (!body || !Array.isArray(body.messages)) return body;
     const projected = guardMarkdownDataImagesForUpstream(projectBatchWrappersForUpstream(body));
     let changed = false;
@@ -120,7 +120,11 @@ function projectToolBatchForUpstream(body) {
         changed = true;
         return outboundMessage;
     });
-    return projectNativeToolResultMedia(changed ? { ...projected, messages } : projected);
+    if (receipts) messages.forEach((message, i) => {
+        const original = body.messages[i];
+        if (message && message !== original && receipts.has(original)) receipts.set(message, receipts.get(original));
+    });
+    return projectNativeToolResultMedia(changed ? { ...projected, messages } : projected, receipts);
 }
 
 function projectBatchWrappersForUpstream(body) {
```

**File**: `modules/vcpLoop/breakpointCompaction.js` (modified, +35/-7)
```diff
@@ -24,6 +24,9 @@ const CARRY_SCAN_LIMIT = 64; // 每句最多往前看这么多个批次
 const BATCH_END_PATTERN = /<<<\[VCP_TOOL_BATCH_END:([^\]\r\n]+)\]>>>/g;
 // 还在路上的存档，按契约点记下，下一句进来可以接着等；只在内存里，后台重启就丢（下一句重新压缩）。
 const carryJobs = new Map();
+// 同一份存档可能通过批次和原生调用两种契约接续。只去重通知，不跳过拼接。
+const notified = new Set();
+const MAX_NOTICES = 4096;
 
 function carryKey(anchor) {
     return createHash('sha256').update(String(anchor)).digest('hex').slice(0, 32);
@@ -502,6 +505,7 @@ function createLoopCompaction({ env = process.env, model = null, requestId, chat
     // 跨回复接着用
     let incoming = null; // Chat 发来的非 system 消息指纹
     let incomingMessages = null; // 同上，消息本身：找契约点在 Chat 历史里的位置
+    let pendingNotice = null;
     let carryMatch = null; // 对得上的契约点：这一句可以接着用
     let lastBatch = null; // 这条回复最近一次发给 Chat 的工具批次 { anchor, k }
     let blocks = new Set(); // 这一句的伪系统块指纹（isRequestBlock）
@@ -544,14 +548,14 @@ function createLoopCompaction({ env = process.env, model = null, requestId, chat
                 console.warn('[BreakpointCompaction] 写入存档或清理过期文件失败:', error.message);
             }
             if (splices && headFingerprints && Number.isInteger(sent.loopCount)) {
-                ready = { k, B: job.B, sentB: B, content, headFingerprints };
+                ready = { noticeId: job.noticeId, k, B: job.B, sentB: B, content, headFingerprints };
             }
             if (job) {
-                job.result = { k, sentB: B, content }; // 回复结束后才回来的存档，由下一句接着用
+                job.result = { noticeId: job.noticeId, k, sentB: B, content }; // 回复结束后才回来的存档，由下一句接着用
                 for (const { anchor, prefix, prefixLen } of job.contracts ?? []) {
                     try {
                         carryWrite(env, carryKey(anchor), {
-                            anchor, prefix, prefixLen, k, content, time: now(), requestId: id,
+                            anchor, prefix, prefixLen, k, content, noticeId: job.noticeId, time: now(), requestId: id,
                         }, now());
                     } catch (error) {
                         console.warn('[BreakpointCompaction] 写入接续记录失败:', error.message);
@@ -643,7 +647,7 @@ function createLoopCompaction({ env = process.env, model = null, requestId, chat
     }
 
     function launch(k, B, sent, jobB, contracts = []) {
-        const job = { B: jobB, contracts };
+        const job = { B: jobB, contracts, noticeId: randomUUID() };
         inflight = job;
         for (const { anchor } of contracts) carryJobs.set(anchor, job);
         pending = startCheckpoint({ k, B, sent, upstream, observedModel: model, headFingerprints: headAtStart, job })
@@ -696,10 +700,34 @@ function createLoopCompaction({ env = process.env, model = null, requestId, chat
         const summary = { round: k, replaced: countBefore - kept, kept, tokensBefore, tokensAfter };
         emit('splice', { k, checkpointK: checkpoint.k, B: checkpoint.B, sentB: checkpoint.sentB, countBefore,
             countAfter: messages.length, usedBefore: used, tokensBefore, tokensAfter, quoteKept: result.quoteKept });
+        const n = checkpoint.headFingerprints.length;
+        const estimate = messages => estimateBodyTokens({ messages });
+        pendingNotice = {
+            key: checkpoint.noticeId ?? createHash('sha256').update(checkpoint.content).digest('hex'),
+            payload: {
+                tokensBefore, tokensAfter, triggerTokens: config.H, waitTokens: config.W,
+                tokenParts: {
+                    system: estimate(result.prefix.slice(0, n)),
+                    archive: estimate(result.prefix.slice(n, n + 1)),
+                    retained: estimate(result.prefix.slice(n + 1)),
+                    tail: tokensAfter - estimate(result.prefix),
+                },
+            },
+        };
         return summary;
     }
 
     return {
+        sendNoticeOnce(writeNotice) {
+            if (!pendingNotice) return;
+            const { key, payload } = pendingNotice;
+            if (!notified.has(key)) {
+                writeNotice(payload);
+                notified.add(key);
+                if (notified.size > MAX_NOTICES) notified.delete(notified.values().next().value);
+            }
+            pendingNotice = null;
+        },
         bindUpstream(target) {
             if (requestsCheckpoints) upstream = target;
         },
@@ -759,9 +787,9 @@ function createLoopCompaction({ env = process.env, model = null, requestId, chat
             const headFingerprints = leadingSystems(messages).map(fingerprint);
             const countBefore = messages.length;
             const tokensBefore = estimateBodyTokens({ messages });
-            const done = record ?? (waiting?.result ? { k: waiting.result.k, content: waiting.result.content } : null);
+            const done = record ?? waiting?.result;
             if (done) {
-                ready = { k: done.k ?? 0, anchor, sentB: null, content: done.content, headFingerprints };
+                ready = { noticeId: done.noticeId, k: done.k ?? 0, an
```

**File**: `tests/breakpointCompactionCarry.test.js` (modified, +11/-0)
```diff
@@ -119,6 +119,17 @@ test('存档按工具批次记下；下一句把契约点及之前换成存档
     const carry = t.rows.find(row => row.type === 'carry');
     assert.equal(carry.anchor, 'A1');
     assert.ok(carry.tokensAfter < carry.tokensBefore);
+    const notices = [];
+    assert.throws(() => loop.sendNoticeOnce(() => { throw new Error('closed'); }), /closed/);
+    loop.sendNoticeOnce(payload => notices.push(payload));
+    const next = t.make();
+    next.noteRequestIn(raw2);
+    const rebuilt = structuredClone(raw2);
+    assert.equal(next.carryInto(rebuilt), true);
+    assert.deepEqual(rebuilt, messages);
+    next.sendNoticeOnce(payload => notices.push(payload));
+    assert.equal(notices.length, 1);
+    assert.equal(notices[0].tokensAfter, carry.tokensAfter);
 });
 
 test('不只紧接的下一句：中间又聊了几句、上一条回复之后改过或重新生成过，契约点还在就接得上', async () => {
```

#### Recent Merged Pull Requests:
- **PR #734** (2026-12-15): fix(stream): 支持上游 MALFORMED_RESPONSE 伴随思考空回的单次内存纠偏恢复 (@InSciTech)
- **PR #733** (2026-12-15): feat(loop): 流式响应提供每轮输入来源和存档生效通知 (@CI-IISATO)
- **PR #731** (2026-12-15): chore(git): 忽略首启自动生成的运行时配置 sarprompt.json (@infinite-vector)
- **PR #730** (2026-12-14): fix(distributed): 修复路由模块重载后同名工具实例丢失及离线设备误判 (@Tallyclone)
- **PR #729** (2026-12-14): 插件商店：防止从商店降级覆盖；显示「已废弃 / 被替代 / 需配置后启用」 (@sunusun-me)
- **PR #727** (2026-12-13): feat(VCPToolBridge): 在工具清单中提供插件类型和执行超时 (@miaotouy)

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

## X. stream): 支持对上游 MALFORMED_RESPONSE 伴随思考的畸形空回做单次内存纠偏恢复

**RULE**:
When implementing operations in `modules/handlers/streamHandler.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lioensky/VCPToolBox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `148b6dfb`: stream): 支持对上游 MALFORMED_RESPONSE 伴随思考的畸形空回做单次内存纠偏恢复. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `modules/handlers/streamHandler.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
        let malformedReason = null;
            content: collectedContentThisTurn, message, malformedFunctionCall, malformedReason,
          const matchedMalformedReason = [choice?.native_finish_reason, choice?.finish_reason]
            .find(reason => typeof reason === 'string' && ['malformed_function_call', 'malformed_response'].includes(reason.toLowerCase()));
          if (matchedMalformedReason) {
            malformedReason = matchedMalformedReason.toUpperCase();
            malformedReason = 'MALFORMED_FUNCTION_CALL';
      console.warn(`[VCP Stream Recovery] requestId=${id || 'unknown'} ${data.malformedReason || 'MALFORMED_FUNCTION_CALL'}，但正文含 ${calls.length} 个可解析 VCP 工具请求；保留正文交由 ToolLoop 执行，不重生成、不执行原生 FC。`);
      // Never replay visible body; only complete parsed body tools can survive malformed FC/response.
      const isExplicitMalformedResponse = data.malformedReason === 'MALFORMED_RESPONSE';
      if (!data.content.trim() && (
        (isExplicitMalformedResponse && !data.hasPayloadError) ||
        !data.message.reasoning_content
      )) {
        const reasonLabel = data.malformedReason || 'MALFORMED_FUNCTION_CALL';
          content: isExplicitMalformedResponse

```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
            content: collectedContentThisTurn, message, malformedFunctionCall,
          if ([choice?.native_finish_reason, choice?.finish_reason]
            .some(reason => typeof reason === 'string' && reason.toLowerCase() === 'malformed_function_call')) {
      console.warn(`[VCP Stream Recovery] requestId=${id || 'unknown'} MALFORMED_FUNCTION_CALL，但正文含 ${calls.length} 个可解析 VCP 工具请求；保留正文交由 ToolLoop 执行，不重生成、不执行原生 FC。`);
      // Never replay visible body; only complete parsed body tools can survive malformed FC.
      if (!data.content.trim() && !data.message.reasoning_content) {
          content: '[系统提示]你的上一个回复在思维链里输出了call导致报错，不要在思维链里输出call啦，正常回复用户的回复吧！'
          console.warn(`[VCP Stream Recovery] requestId=${id || 'unknown'} 上游 HTTP ${aiResponse.status} 返回 MALFORMED_FUNCTION_CALL；正在 ToolLoop 内追加 user 纠偏消息并直接补发上游（第 1/1 次，不经过预消息处理管线，不结束前端 SSE）。`);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `148b6dfb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
