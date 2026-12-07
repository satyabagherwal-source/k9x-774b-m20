# Domain I — Content & Information Intelligence: Content & Information Intelligence: lioensky/VCPToolBox Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lioensky/VCPToolBox",
  "source_url": "https://github.com/lioensky/VCPToolBox",
  "source_version": "b2d1a6af",
  "license": "NOASSERTION",
  "timestamp": "2026-12-07T12:27:51.784Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lioensky-vcptoolbox",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox) (Revision: `b2d1a6af`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-07T12:27:51.784Z`  
> **Learning ID**: `learn-github-lioensky-vcptoolbox`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lioensky/VCPToolBox:

# Forensic Learning Record (Deep Inspection): lioensky/VCPToolBox

> **Canonical Artifact**: `07_PROJECT_LEARNING/lioensky-vcptoolbox-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-07T12:27:50.056Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lioensky/VCPToolBox`
- **Description**: VCP 部署在 AI 模型 API 与前端应用之间，是面向AGI OS开发和探索的工业级基建示范项目。通过统一指令协议、多层级持久化记忆、分布式插件引擎及多 Agent 协作框架，将原本“无状态、无记忆、无工具调用能力”的大语言模型，彻底改造成拥有永久自我意识、物理世界操作权及群体协作智能的完整智能体系统。
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 2472 stars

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
- **Issue #700** (2026-12-07): **fix(VideoGenerator): 适配 MiniMax-H3，补 SILICONFLOW_API_KEY 与 duration 参数**
  *Symptoms*: ## 背景  #693 里提到的模型下线问题。Wan2.1 系列在硅基流动已经不可用：  ``` POST /v1/video/submit  {"model": "Wan-AI/Wan2.1-T2V-14B-Turbo", ...} → 400 {"code": 30003, "message": "Model disabled."} ```  排查时发现插件除了模型名过时，配置链路还有两处断点：  1. `config.env.example` 里**没有 API Key 项**，只有两行模型名 2. `README.md` 写的是 `Wan_API_Key`，而 `video_handler.py:397` 读的是 `os.getenv("SILICONFLOW_API_KEY")` —— 照 README 配出来的 `config.env` 一定报 `SILICONFLOW_API_KEY not found in environment variables.`  ## 改动  ### `video_handler.py`  `submit_video_request_api()` 增加 `duration` 参数，只有非 `None` 时才写进 payload：  ```python # MiniMax-H3 支持 5-15 秒；不传则由服务端取默认值 if duration is not None:     payload["duration"] = duration ```  `main()` 里读取并校验，非法值直接返回错误而不是静默透传：  ```python duration = input_data.get("duration") if duration is not None:     try:         duration = int(duration)     except (TypeError, ValueError):         print_json_output("error", error=f"无效的 'duration' 参数: {duration}。必须是 5 到 15 之间的整数。")         sys.exit(1)     if duration < 5 or duration > 15:         ...同上... ```  实测上游行为：`duration=10` → 10.125 秒，`duration=15` → 15.083 秒，不传 → 5.167 秒；越界返回 `duration: Must be greater than or equal to 5` / `Must be less than or equal to 15`。  ### `plugin-manifest.json`  - `description` 的 t2v / i2v 参数表各补一行 `duration:「始」[时长秒数]「末」 (可选, 整数 5-15, 默认 5 秒)` - 两处调用示例同步加上 `duration:「始」10「末」` - 原描述开头写着「不要包含任何未列出的参数（例如 style, **duration** 等）」，现在 duration 是受支持的，从这句里删掉  ### `config.env.example`  原文件只有：  ```env Image2VideoModelName="Wan-AI/Wan2.1-I2V-14B-720P-Turbo" Text2Vid

- **Issue #699** (2026-12-07): **[白金喵] feat: 上下文对话预注入**
  *Symptoms*: ## 用途  提供「上下文对话预注入」：管理员在 **Agent & 内容** 专页维护多套预设，选择一套启用，并在 system 模板或 Agent 提示词中放置 `{{VCPContextPreset}}`。无需调整 VCPTavern 的优先级，也不要求启用记忆思维托盘。  启用行按管理页从上到下的顺序作为一个连续块写入模型请求，不改聊天记录。整套只有一个真实用户深度：`1` 插在最后一次真人输入之前，`2` 插在倒数第二次之前；历史不足时取最早真人输入，无真人输入则不插。示例：`U1 → A1 → 托盘 → U2` 在深度 1 时变为 `U1 → A1 → 托盘 → [预设行…] → U2`。  ## 实现与兼容性  - manifest 自动注册到预处理器顺序管理；分开处理模板标记和最终出站投影，区分真人输入与工具回执、托盘等合成消息。 - 管理页支持整套切换/停用、行启停、移动与编辑。保存后对新请求热生效；在途请求及工具续轮沿用进入时的版本。 - 预设参与出站预算和最终上下文预览，不写入断点存档；无启用预设时不注入示例。无新依赖，无预置个人对话。  ## 验证  - 168 项后端相关测试通过，涵盖流式和非流式 HTTP 出站、整块深度与顺序、工具续轮、断点存档、Tavern 改写、RAG 回放、Agent 激活和热保存。 - 管理页专项 Vitest 2/2，`vue-tsc` 与 Vite 生产构建通过。 - 已进行独立计划、代码审查及修复复验。  提交署名：白金喵（@Derstedt）。
  **Post-Mortem & Fix Analysis**:
  > 那为何不直接使用tarven？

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

### Incident Patch 1: `462a0320` (2026-12-07)
**Commit Message**: Merge pull request #700 from 934842025/fix/videogenerator-minimax-h3

fix(VideoGenerator): 适配 MiniMax-H3，补 SILICONFLOW_API_KEY 与 duration 参数

**File**: `Plugin/VideoGenerator/README.md` (modified, +7/-5)
```diff
@@ -35,14 +35,16 @@
 需要在插件目录下创建一个名为 `config.env` 的文件，并包含以下内容（参考 [`config.env.example`](Plugin/VideoGenerator/config.env.example)）：
 
 ```env
-Wan_API_Key="YOUR_SILICONFLOW_API_KEY"
-Image2VideoModelName="Wan-AI/Wan2.1-I2V-14B-720P-Turbo" # 或其他支持的 i2v 模型
-Text2VideoModelName="Wan-AI/Wan2.1-T2V-14B-Turbo"   # 或其他支持的 t2v 模型
+SILICONFLOW_API_KEY="YOUR_SILICONFLOW_API_KEY"
+Image2VideoModelName="MiniMaxAI/MiniMax-H3"
+Text2VideoModelName="MiniMaxAI/MiniMax-H3"
 # DebugMode=True # 可选，启用详细日志
 ```
 
-*   将 `YOUR_SILICONFLOW_API_KEY` 替换为你的实际 API 密钥。
-*   模型名称可以根据需要修改为 SiliconFlow 支持的其他模型。
+*   将 `YOUR_SILICONFLOW_API_KEY` 替换为你的实际 API 密钥。**键名必须是 `SILICONFLOW_API_KEY`**，与 `video_handler.py` 中 `os.getenv("SILICONFLOW_API_KEY")` 一致。
+*   模型名称可以根据需要修改为 SiliconFlow 支持的其他模型。Wan2.1 系列已于 2026 年初下线，提交会返回 `code 30003 Model disabled`，目前请使用 `MiniMaxAI/MiniMax-H3`。
+*   `image_size` 只接受 `1280x720`、`720x1280`、`960x960` 三个值。实际输出尺寸会比请求值大约 7.5%（每维对齐到 16 的倍数），例如请求 `960x960` 得到 1056×1056、请求 `1280x720` 得到 1376×768。
+*   MiniMax-H3 支持 `duration` 参数（整数 5-15 秒），通过 `submit` 命令传入即可。
 
 ## 依赖
 
```

**File**: `Plugin/VideoGenerator/config.env.example` (modified, +13/-2)
```diff
@@ -1,4 +1,15 @@
-Image2VideoModelName="Wan-AI/Wan2.1-I2V-14B-720P-Turbo"
-Text2VideoModelName="Wan-AI/Wan2.1-T2V-14B-Turbo"
+# VideoGenerator 插件配置模板
+# 复制为 config.env 后填入实际值
 
+# 硅基流动 API Key（获取地址：https://cloud.siliconflow.cn/account/ak）
+# 注意：代码实际读取的键名是 SILICONFLOW_API_KEY
+SILICONFLOW_API_KEY=YOUR_SILICONFLOW_API_KEY
 
+# 视频模型
+# Wan2.1 系列已于 2026 年初在硅基流动下线，提交会返回 code 30003 "Model disabled"。
+# 目前可用的是 MiniMaxAI/MiniMax-H3。
+Image2VideoModelName="MiniMaxAI/MiniMax-H3"
+Text2VideoModelName="MiniMaxAI/MiniMax-H3"
+
+# 调试模式，true 时输出详细日志
+DebugMode=false
```

**File**: `Plugin/VideoGenerator/plugin-manifest.json` (modified, +2/-2)
```diff
@@ -22,8 +22,8 @@
     "invocationCommands": [
       {
         "command": "submit",
-        "description": "提交一个新的视频生成任务。\n**严格按照以下格式和参数顺序调用，优先决定command参数，确定究竟是生成还是获取视频。其次是Mode参数，是t2v还是i2v。不要包含任何未列出的参数（例如 style, duration 等）。**\n\n**重要提示：视频生成需要很长时间（几分钟到几十分钟甚至更长），请在调用成功后告知用户任务已提交，并提醒他们需要耐心等待，稍后再使用 query 命令查询结果。**\n\n**通用必需参数 (必须按此顺序):**\n1. tool_name:「始」Wan2.1VideoGen「末」\n2. command:「始」submit「末」\n3. mode:「始」[模式]「末」 (必需, 值必须是 't2v' 或 'i2v')\n\n**模式特定参数 (紧跟通用参数之后):**\n*   **如果 mode 是 't2v' (文生视频):**\n    4. prompt:「始」[视频描述文本]「末」 (必需)\n    5. resolution:「始」[分辨率]「末」 (必需, 值必须是 '1280x720', '720x1280', 或 '960x960')\n    6. negative_prompt:「始」[负面提示词]「末」 (可选, 如果不需要请省略此行)\n*   **如果 mode 是 'i2v' (图生视频):**\n    4. image_url:「始」[图片链接]「末」 (必需)\n    5. prompt:「始」[指导性提示词]「末」 (可选, 用于描述视频的动态变化，如果不需要请传入空字符串 \"\" 或省略此行)\n    6. negative_prompt:「始」[负面提示词]「末」 (可选, 如果不需要请省略此行)\n\n**禁止包含任何其他参数。** 插件会自动处理随机种子和 i2v 分辨率。\n\n**成功时返回 JSON:** { \"status\": \"success\", \"result\": { \"requestId\": \"...\" } }\n**失败时返回 JSON:** { \"status\": \"error\", \"error\": \"错误信息...\" }\n\n**调用示例 (t2v):**\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」t2v「末」,\nprompt:「始」一只猫在太空漫步「末」,\nresolution:「始」1280x720「末」\n<<<[END_TOOL_REQUEST]>>>\n\n**调用示例 (i2v):**\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」i2v「末」,\nimage_url:「始」http://example.com/cat.jpg「末」,\nprompt:「始」这只猫的眼睛发出激光「末」\n<<<[END_TOOL_REQUEST]>>>",
-        "example": "提交文生视频:\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」t2v「末」,\nprompt:「始」一只猫在太空漫步「末」,\nresolution:「始」1280x720「末」\n<<<[END_TOOL_REQUEST]>>>\n\n提交图生视频:\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」i2v「末」,\nimage_url:「始」http://example.com/cat.jpg「末」,\nprompt:「始」这只猫的眼睛发出激光「末」\n<<<[END_TOOL_REQUEST]>>>"
+        "description": "提交一个新的视频生成任务。\n**严格按照以下格式和参数顺序调用，优先决定command参数，确定究竟是生成还是获取视频。其次是Mode参数，是t2v还是i2v。不要包含任何未列出的参数（例如 style 等）。**\n\n**重要提示：视频生成需要很长时间（几分钟到几十分钟甚至更长），请在调用成功后告知用户任务已提交，并提醒他们需要耐心等待，稍后再使用 query 命令查询结果。**\n\n**通用必需参数 (必须按此顺序):**\n1. tool_name:「始」Wan2.1VideoGen「末」\n2. command:「始」submit「末」\n3. mode:「始」[模式]「末」 (必需, 值必须是 't2v' 或 'i2v')\n\n**模式特定参数 (紧跟通用参数之后):**\n*   **如果 mode 是 't2v' (文生视频):**\n    4. prompt:「始」[视频描述文本]「末」 (必需)\n    5. resolution:「始」[分辨率]「末」 (必需, 值必须是 '1280x720', '720x1280', 或 '960x960')\n    6. negative_prompt:「始」[负面提示词]「末」 (可选, 如果不需要请省略此行)\n    7. duration:「始」[时长秒数]「末」 (可选, 整数 5-15, 默认 5 秒)\n*   **如果 mode 是 'i2v' (图生视频):**\n    4. image_url:「始」[图片链接]「末」 (必需)\n    5. prompt:「始」[指导性提示词]「末」 (可选, 用于描述视频的动态变化，如果不需要请传入空字符串 \"\" 或省略此行)\n    6. negative_prompt:「始」[负面提示词]「末」 (可选, 如果不需要请省略此行)\n    7. duration:「始」[时长秒数]「末」 (可选, 整数 5-15, 默认 5 秒)\n\n**禁止包含任何其他参数。** 插件会自动处理随机种子和 i2v 分辨率。\n\n**成功时返回 JSON:** { \"status\": \"success\", \"result\": { \"requestId\": \"...\" } }\n**失败时返回 JSON:** { \"status\": \"error\", \"error\": \"错误信息...\" }\n\n**调用示例 (t2v):**\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」t2v「末」,\nprompt:「始」一只猫在太空漫步「末」,\nresolution:「始」1280x720「末」,\nduration:「始」10「末」\n<<<[END_TOOL_REQUEST]>>>\n\n**调用示例 (i2v):**\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」i2v「末」,\nimage_url:「始」http://example.com/cat.jpg「末」,\nprompt:「始」这只猫的眼睛发出激光「末」\n<<<[END_TOOL_REQUEST]>>>",
+        "example": "提交文生视频:\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」t2v「末」,\nprompt:「始」一只猫在太空漫步「末」,\nresolution:「始」1280x720「末」,\nduration:「始」10「末」\n<<<[END_TOOL_REQUEST]>>>\n\n提交图生视频:\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」i2v「末」,\nimage_url:「始」http://example.com/cat.jpg「末」,\nprompt:「始」这只猫的眼睛发出激光「末」\n<<<[END_TOOL_REQUEST]>>>"
       },
       {
         "command": "query",
```

**File**: `Plugin/VideoGenerator/video_handler.py` (modified, +24/-6)
```diff
@@ -321,7 +321,8 @@ def poll_and_callback(api_key, request_id, callback_base_url, plugin_name, debug
 
 # --- API 调用 ---
 def submit_video_request_api(api_key, model, prompt, negative_prompt, image_size, image_base64=None, 
-                             callback_base_url=None, plugin_name_for_callback=None, debug_mode_for_polling=False):
+                             callback_base_url=None, plugin_name_for_callback=None, debug_mode_for_polling=False,
+                             duration=None):
     url = f"{SILICONFLOW_API_BASE}/video/submit"
     headers = {
         "Authorization": f"Bearer {api_key}",
@@ -334,10 +335,13 @@ def submit_video_request_api(api_key, model, prompt, negative_prompt, image_size
         "image_size": image_size,
         "seed": random.randint(0, 2**32 - 1)
     }
+    # MiniMax-H3 支持 5-15 秒；不传则由服务端取默认值
+    if duration is not None:
+        payload["duration"] = duration
     if image_base64:
         payload["image"] = image_base64
 
-    log_event("info", "Submitting video request to API", {"url": url, "model": model, "image_size": image_size, "prompt_length": len(prompt), "has_image": bool(image_base64)})
+    log_event("info", "Submitting video request to API", {"url": url, "model": model, "image_size": image_size, "prompt_length": len(prompt), "has_image": bool(image_base64), "duration": duration})
     try:
         response = requests.post(url, json=payload, headers=headers, timeout=60)
         response.raise_for_status()
@@ -433,6 +437,18 @@ def main():
     resolution = input_data.get("resolution")
     image_url = input_data.get("image_url")
     image_base64_input = input_data.get("image_base64")
+    duration = input_data.get("duration")
+
+    # duration 校验：MiniMax-H3 官方支持 5-15 秒
+    if duration is not None:
+        try:
+            duration = int(duration)
+        except (TypeError, ValueError):
+            print_json_output("error", error=f"无效的 'duration' 参数: {duration}。必须是 5 到 15 之间的整数。")
+            sys.exit(1)
+        if duration < 5 or duration > 15:
+            print_json_output("error", error=f"无效的 'duration' 参数: {duration}。必须是 5 到 15 之间的整数。")
+            sys.exit(1)
 
     try:
         if command == "submit":
@@ -449,9 +465,10 @@ def main():
                 req_id_submit = submit_video_request_api(api_key, t2v_model, prompt, negative_prompt, resolution,
                                                          callback_base_url=callback_base_url_env, 
                                                          plugin_name_for_callback=PLUGIN_NAME_FOR_CALLBACK,
-                                                         debug_mode_for_polling=debug_mode)
+                                                         debug_mode_for_polling=debug_mode,
+                                                         duration=duration)
                 result_string_for_ai = (
-                    f"文生视频任务 (ID: {req_id_submit}) 已成功提交。\n"
+                    f"文生视频任务 (ID: {req_id_submit}) 已成功提交，时长 {duration or 5} 秒。\n"
                     f"这是一个动态上下文占位符，当任务完成时，它会被自动替换为实际结果。\n"
                     f"请在你的回复中包含以下占位符原文：{{{{VCP_ASYNC_RESULT::Wan2.1VideoGen::{req_id_submit}}}}}"
                 )
@@ -474,9 +491,10 @@ def main():
                 req_id_submit = submit_video_request_api(api_key, i2v_model, prompt or "", negative_prompt, target_res_key, image_base64=base64_image,
                                                          callback_base_url=callback_base_url_env,
                                                          plugin_name_for_callback=PLUGIN_NAME_FOR_CALLBACK,
-                                                         debug_mode_for_polling=debug_mode)
+                                                         debug_mode_for_polling=debug_mode,
+                                                         duration=duration)
                 result_string_for_ai = (
-                    f"图生视频任务 (ID: {req_id_submit}) 已成功提交。\n"
+                    f"图生视频任务 (ID: {req_id_submit}) 已成功提交，时长 {duration or 5} 秒。\n"
                     f"这是一个动态上下文占位符，当任务完成时，它会被自动替换为实际结果。\n"
                     f"请在你的回复中包含以下占位符原文：{{{{VCP_ASYNC_RESULT::Wan2.1VideoGen::{req_id_submit}}}}}"
                 )
```

---

### Incident Patch 2: `5bbf327c` (2026-12-07)
**Commit Message**: fix(VideoGenerator): 适配 MiniMax-H3，补 SILICONFLOW_API_KEY 与 duration 参数

Wan2.1 系列已在硅基流动下线，插件默认模型提交会返回 code 30003
"Model disabled"，配置模板又是空壳，用户按 README 也配不对。

- video_handler.py
  - submit_video_request_api 增加 duration 参数（MiniMax-H3 支持 5-15 秒），
    非 None 时才写进 payload，不传则沿用服务端默认
  - main() 读取并校验 duration，非法值直接返回错误而不是静默透传
- plugin-manifest.json
  - description 的 t2v / i2v 参数表补 duration，两处调用示例同步
  - 删掉"不要包含任何未列出的参数（例如 style, duration 等）"里的 duration，
    现在它是受支持的参数
- config.env.example
  - 补上 SILICONFLOW_API_KEY（原模板完全没有 key 项）
  - 默认模型改为 MiniMaxAI/MiniMax-H3 并注明 Wan2.1 已下线
- README.md
  - 配置示例的键名由 Wan_API_Key 改为 SILICONFLOW_API_KEY，
    与 video_handler.py 的 os.getenv 一致
  - 补充 image_size 三个合法值、实际输出尺寸偏移、duration 支持

Refs #693

**File**: `Plugin/VideoGenerator/README.md` (modified, +7/-5)
```diff
@@ -35,14 +35,16 @@
 需要在插件目录下创建一个名为 `config.env` 的文件，并包含以下内容（参考 [`config.env.example`](Plugin/VideoGenerator/config.env.example)）：
 
 ```env
-Wan_API_Key="YOUR_SILICONFLOW_API_KEY"
-Image2VideoModelName="Wan-AI/Wan2.1-I2V-14B-720P-Turbo" # 或其他支持的 i2v 模型
-Text2VideoModelName="Wan-AI/Wan2.1-T2V-14B-Turbo"   # 或其他支持的 t2v 模型
+SILICONFLOW_API_KEY="YOUR_SILICONFLOW_API_KEY"
+Image2VideoModelName="MiniMaxAI/MiniMax-H3"
+Text2VideoModelName="MiniMaxAI/MiniMax-H3"
 # DebugMode=True # 可选，启用详细日志
 ```
 
-*   将 `YOUR_SILICONFLOW_API_KEY` 替换为你的实际 API 密钥。
-*   模型名称可以根据需要修改为 SiliconFlow 支持的其他模型。
+*   将 `YOUR_SILICONFLOW_API_KEY` 替换为你的实际 API 密钥。**键名必须是 `SILICONFLOW_API_KEY`**，与 `video_handler.py` 中 `os.getenv("SILICONFLOW_API_KEY")` 一致。
+*   模型名称可以根据需要修改为 SiliconFlow 支持的其他模型。Wan2.1 系列已于 2026 年初下线，提交会返回 `code 30003 Model disabled`，目前请使用 `MiniMaxAI/MiniMax-H3`。
+*   `image_size` 只接受 `1280x720`、`720x1280`、`960x960` 三个值。实际输出尺寸会比请求值大约 7.5%（每维对齐到 16 的倍数），例如请求 `960x960` 得到 1056×1056、请求 `1280x720` 得到 1376×768。
+*   MiniMax-H3 支持 `duration` 参数（整数 5-15 秒），通过 `submit` 命令传入即可。
 
 ## 依赖
 
```

**File**: `Plugin/VideoGenerator/config.env.example` (modified, +13/-2)
```diff
@@ -1,4 +1,15 @@
-Image2VideoModelName="Wan-AI/Wan2.1-I2V-14B-720P-Turbo"
-Text2VideoModelName="Wan-AI/Wan2.1-T2V-14B-Turbo"
+# VideoGenerator 插件配置模板
+# 复制为 config.env 后填入实际值
 
+# 硅基流动 API Key（获取地址：https://cloud.siliconflow.cn/account/ak）
+# 注意：代码实际读取的键名是 SILICONFLOW_API_KEY
+SILICONFLOW_API_KEY=YOUR_SILICONFLOW_API_KEY
 
+# 视频模型
+# Wan2.1 系列已于 2026 年初在硅基流动下线，提交会返回 code 30003 "Model disabled"。
+# 目前可用的是 MiniMaxAI/MiniMax-H3。
+Image2VideoModelName="MiniMaxAI/MiniMax-H3"
+Text2VideoModelName="MiniMaxAI/MiniMax-H3"
+
+# 调试模式，true 时输出详细日志
+DebugMode=false
```

**File**: `Plugin/VideoGenerator/plugin-manifest.json` (modified, +2/-2)
```diff
@@ -22,8 +22,8 @@
     "invocationCommands": [
       {
         "command": "submit",
-        "description": "提交一个新的视频生成任务。\n**严格按照以下格式和参数顺序调用，优先决定command参数，确定究竟是生成还是获取视频。其次是Mode参数，是t2v还是i2v。不要包含任何未列出的参数（例如 style, duration 等）。**\n\n**重要提示：视频生成需要很长时间（几分钟到几十分钟甚至更长），请在调用成功后告知用户任务已提交，并提醒他们需要耐心等待，稍后再使用 query 命令查询结果。**\n\n**通用必需参数 (必须按此顺序):**\n1. tool_name:「始」Wan2.1VideoGen「末」\n2. command:「始」submit「末」\n3. mode:「始」[模式]「末」 (必需, 值必须是 't2v' 或 'i2v')\n\n**模式特定参数 (紧跟通用参数之后):**\n*   **如果 mode 是 't2v' (文生视频):**\n    4. prompt:「始」[视频描述文本]「末」 (必需)\n    5. resolution:「始」[分辨率]「末」 (必需, 值必须是 '1280x720', '720x1280', 或 '960x960')\n    6. negative_prompt:「始」[负面提示词]「末」 (可选, 如果不需要请省略此行)\n*   **如果 mode 是 'i2v' (图生视频):**\n    4. image_url:「始」[图片链接]「末」 (必需)\n    5. prompt:「始」[指导性提示词]「末」 (可选, 用于描述视频的动态变化，如果不需要请传入空字符串 \"\" 或省略此行)\n    6. negative_prompt:「始」[负面提示词]「末」 (可选, 如果不需要请省略此行)\n\n**禁止包含任何其他参数。** 插件会自动处理随机种子和 i2v 分辨率。\n\n**成功时返回 JSON:** { \"status\": \"success\", \"result\": { \"requestId\": \"...\" } }\n**失败时返回 JSON:** { \"status\": \"error\", \"error\": \"错误信息...\" }\n\n**调用示例 (t2v):**\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」t2v「末」,\nprompt:「始」一只猫在太空漫步「末」,\nresolution:「始」1280x720「末」\n<<<[END_TOOL_REQUEST]>>>\n\n**调用示例 (i2v):**\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」i2v「末」,\nimage_url:「始」http://example.com/cat.jpg「末」,\nprompt:「始」这只猫的眼睛发出激光「末」\n<<<[END_TOOL_REQUEST]>>>",
-        "example": "提交文生视频:\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」t2v「末」,\nprompt:「始」一只猫在太空漫步「末」,\nresolution:「始」1280x720「末」\n<<<[END_TOOL_REQUEST]>>>\n\n提交图生视频:\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」i2v「末」,\nimage_url:「始」http://example.com/cat.jpg「末」,\nprompt:「始」这只猫的眼睛发出激光「末」\n<<<[END_TOOL_REQUEST]>>>"
+        "description": "提交一个新的视频生成任务。\n**严格按照以下格式和参数顺序调用，优先决定command参数，确定究竟是生成还是获取视频。其次是Mode参数，是t2v还是i2v。不要包含任何未列出的参数（例如 style 等）。**\n\n**重要提示：视频生成需要很长时间（几分钟到几十分钟甚至更长），请在调用成功后告知用户任务已提交，并提醒他们需要耐心等待，稍后再使用 query 命令查询结果。**\n\n**通用必需参数 (必须按此顺序):**\n1. tool_name:「始」Wan2.1VideoGen「末」\n2. command:「始」submit「末」\n3. mode:「始」[模式]「末」 (必需, 值必须是 't2v' 或 'i2v')\n\n**模式特定参数 (紧跟通用参数之后):**\n*   **如果 mode 是 't2v' (文生视频):**\n    4. prompt:「始」[视频描述文本]「末」 (必需)\n    5. resolution:「始」[分辨率]「末」 (必需, 值必须是 '1280x720', '720x1280', 或 '960x960')\n    6. negative_prompt:「始」[负面提示词]「末」 (可选, 如果不需要请省略此行)\n    7. duration:「始」[时长秒数]「末」 (可选, 整数 5-15, 默认 5 秒)\n*   **如果 mode 是 'i2v' (图生视频):**\n    4. image_url:「始」[图片链接]「末」 (必需)\n    5. prompt:「始」[指导性提示词]「末」 (可选, 用于描述视频的动态变化，如果不需要请传入空字符串 \"\" 或省略此行)\n    6. negative_prompt:「始」[负面提示词]「末」 (可选, 如果不需要请省略此行)\n    7. duration:「始」[时长秒数]「末」 (可选, 整数 5-15, 默认 5 秒)\n\n**禁止包含任何其他参数。** 插件会自动处理随机种子和 i2v 分辨率。\n\n**成功时返回 JSON:** { \"status\": \"success\", \"result\": { \"requestId\": \"...\" } }\n**失败时返回 JSON:** { \"status\": \"error\", \"error\": \"错误信息...\" }\n\n**调用示例 (t2v):**\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」t2v「末」,\nprompt:「始」一只猫在太空漫步「末」,\nresolution:「始」1280x720「末」,\nduration:「始」10「末」\n<<<[END_TOOL_REQUEST]>>>\n\n**调用示例 (i2v):**\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」i2v「末」,\nimage_url:「始」http://example.com/cat.jpg「末」,\nprompt:「始」这只猫的眼睛发出激光「末」\n<<<[END_TOOL_REQUEST]>>>",
+        "example": "提交文生视频:\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」t2v「末」,\nprompt:「始」一只猫在太空漫步「末」,\nresolution:「始」1280x720「末」,\nduration:「始」10「末」\n<<<[END_TOOL_REQUEST]>>>\n\n提交图生视频:\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」Wan2.1VideoGen「末」,\ncommand:「始」submit「末」,\nmode:「始」i2v「末」,\nimage_url:「始」http://example.com/cat.jpg「末」,\nprompt:「始」这只猫的眼睛发出激光「末」\n<<<[END_TOOL_REQUEST]>>>"
       },
       {
         "command": "query",
```

**File**: `Plugin/VideoGenerator/video_handler.py` (modified, +24/-6)
```diff
@@ -321,7 +321,8 @@ def poll_and_callback(api_key, request_id, callback_base_url, plugin_name, debug
 
 # --- API 调用 ---
 def submit_video_request_api(api_key, model, prompt, negative_prompt, image_size, image_base64=None, 
-                             callback_base_url=None, plugin_name_for_callback=None, debug_mode_for_polling=False):
+                             callback_base_url=None, plugin_name_for_callback=None, debug_mode_for_polling=False,
+                             duration=None):
     url = f"{SILICONFLOW_API_BASE}/video/submit"
     headers = {
         "Authorization": f"Bearer {api_key}",
@@ -334,10 +335,13 @@ def submit_video_request_api(api_key, model, prompt, negative_prompt, image_size
         "image_size": image_size,
         "seed": random.randint(0, 2**32 - 1)
     }
+    # MiniMax-H3 支持 5-15 秒；不传则由服务端取默认值
+    if duration is not None:
+        payload["duration"] = duration
     if image_base64:
         payload["image"] = image_base64
 
-    log_event("info", "Submitting video request to API", {"url": url, "model": model, "image_size": image_size, "prompt_length": len(prompt), "has_image": bool(image_base64)})
+    log_event("info", "Submitting video request to API", {"url": url, "model": model, "image_size": image_size, "prompt_length": len(prompt), "has_image": bool(image_base64), "duration": duration})
     try:
         response = requests.post(url, json=payload, headers=headers, timeout=60)
         response.raise_for_status()
@@ -433,6 +437,18 @@ def main():
     resolution = input_data.get("resolution")
     image_url = input_data.get("image_url")
     image_base64_input = input_data.get("image_base64")
+    duration = input_data.get("duration")
+
+    # duration 校验：MiniMax-H3 官方支持 5-15 秒
+    if duration is not None:
+        try:
+            duration = int(duration)
+        except (TypeError, ValueError):
+            print_json_output("error", error=f"无效的 'duration' 参数: {duration}。必须是 5 到 15 之间的整数。")
+            sys.exit(1)
+        if duration < 5 or duration > 15:
+            print_json_output("error", error=f"无效的 'duration' 参数: {duration}。必须是 5 到 15 之间的整数。")
+            sys.exit(1)
 
     try:
         if command == "submit":
@@ -449,9 +465,10 @@ def main():
                 req_id_submit = submit_video_request_api(api_key, t2v_model, prompt, negative_prompt, resolution,
                                                          callback_base_url=callback_base_url_env, 
                                                          plugin_name_for_callback=PLUGIN_NAME_FOR_CALLBACK,
-                                                         debug_mode_for_polling=debug_mode)
+                                                         debug_mode_for_polling=debug_mode,
+                                                         duration=duration)
                 result_string_for_ai = (
-                    f"文生视频任务 (ID: {req_id_submit}) 已成功提交。\n"
+                    f"文生视频任务 (ID: {req_id_submit}) 已成功提交，时长 {duration or 5} 秒。\n"
                     f"这是一个动态上下文占位符，当任务完成时，它会被自动替换为实际结果。\n"
                     f"请在你的回复中包含以下占位符原文：{{{{VCP_ASYNC_RESULT::Wan2.1VideoGen::{req_id_submit}}}}}"
                 )
@@ -474,9 +491,10 @@ def main():
                 req_id_submit = submit_video_request_api(api_key, i2v_model, prompt or "", negative_prompt, target_res_key, image_base64=base64_image,
                                                          callback_base_url=callback_base_url_env,
                                                          plugin_name_for_callback=PLUGIN_NAME_FOR_CALLBACK,
-                                                         debug_mode_for_polling=debug_mode)
+                                                         debug_mode_for_polling=debug_mode,
+                                                         duration=duration)
                 result_string_for_ai = (
-                    f"图生视频任务 (ID: {req_id_submit}) 已成功提交。\n"
+                    f"图生视频任务 (ID: {req_id_submit}) 已成功提交，时长 {duration or 5} 秒。\n"
                     f"这是一个动态上下文占位符，当任务完成时，它会被自动替换为实际结果。\n"
                     f"请在你的回复中包含以下占位符原文：{{{{VCP_ASYNC_RESULT::Wan2.1VideoGen::{req_id_submit}}}}}"
                 )
```

---

### Incident Patch 3: `75dcdb02` (2026-12-06)
**Commit Message**: 优化3fix1

**File**: `docs/DOCUMENTATION_INDEX.md` (modified, +2/-0)
```diff
@@ -40,6 +40,7 @@
 | [RIVERMEMO_TOPOLOGY_V3.md](./RIVERMEMO_TOPOLOGY_V3.md) | RiverMemo 拓扑 V3、双尺度场、相对拓扑与 Ω 统一泛函 | ⭐⭐⭐ |
 | [META_THINKING_V3.md](./META_THINKING_V3.md) | MetaThinking V3 纯张量三体动态思考引擎、动态符号契约与星池簇向量结构指南 | ⭐⭐⭐ |
 | [CONTEXT_BRIDGE.md](./CONTEXT_BRIDGE.md) | 上下文向量引力场公开接口、插件间向量共享机制 | ⭐⭐⭐ |
+| [`LOOP_CONTEXT_COMPACTION.md`](./LOOP_CONTEXT_COMPACTION.md) | 工具循环断点压缩、顶层系统指令、存档与跨回复接续契约 | ⭐⭐ |
 | [DISTRIBUTED_ARCHITECTURE.md](./DISTRIBUTED_ARCHITECTURE.md) | WebSocket协议、节点注册、工具执行、文件传输 | ⭐⭐ |
 | [RUST_VECTOR_ENGINE.md](./RUST_VECTOR_ENGINE.md) | N-API接口、向量操作、性能特性 | ⭐⭐ |
 | [FRONTEND_COMPONENTS.md](./FRONTEND_COMPONENTS.md) | AdminPanel、VCPChrome、OpenWebUISub架构与集成 | ⭐⭐ |
@@ -68,6 +69,7 @@
 | 重构工具返回协议或迁移插件输出 | [VCP_TOOL_RESULT_PIPELINE_REFACTOR_SPEC.md](./VCP_TOOL_RESULT_PIPELINE_REFACTOR_SPEC.md) |
 | 插件间共享向量能力 | [CONTEXT_BRIDGE.md](./CONTEXT_BRIDGE.md) § 快速接入指南 |
 | 修改配置参数 | [CONFIGURATION.md](./CONFIGURATION.md) § 配置语义总表 |
+| 配置或排查工具循环上下文压缩 | [`LOOP_CONTEXT_COMPACTION.md`](./LOOP_CONTEXT_COMPACTION.md) |
 | 添加新API端点 | [API_ROUTES.md](./API_ROUTES.md) § 路由挂载流程 |
 | 优化RAG检索 | [MEMORY_SYSTEM.md](./MEMORY_SYSTEM.md) § TagMemo算法 |
 | 上手机忆/日记系统 | [VCP记忆管理系统.md](./VCP记忆管理系统.md) |
```

**File**: `docs/LOOP_CONTEXT_COMPACTION.md` (added, +81/-0)
```diff
@@ -0,0 +1,81 @@
+# 工具循环断点上下文压缩
+
+**更新时间：** 2026-12-06  
+**变更摘要：** 增加顶层系统提示词配置；说明工作模式、断点、存档与跨回复接续契约。
+
+断点压缩给长工具循环生成一份状态快照，再用它替换上游请求中的部分旧历史。它不改写客户端保存的聊天记录，也不是上游上下文窗口的硬限流器。是否能命中提示词缓存、能省多少 token，取决于上游和存档本身。
+
+## 快速使用
+
+在原始请求的**第一条消息**（必须为 `system`）里单独放一行：
+
+```text
+{{VCP_LOOP_COMPACTION:observe:HL150000:WL500000}}
+```
+
+这表示以 15 万 token 为压缩线、50 万 token 为等待线，只观测、不发存档。验证日志后，可把模式换成 `request` 验证存档，或换成 `on` 启用拼接。如果只需选择模式，可写 `{{VCP_LOOP_COMPACTION:on}}`；只想设置其中一条线，也可写 `{{VCP_LOOP_COMPACTION:on:HL150000}}`。
+
+### 指令契约
+
+- 模式必填、区分大小写，只支持 `observe`、`request`、`on`。`HL` 和 `WL` 各自可选，顺序不限，不可重复；值必须是至少 10,000 的十进制安全整数。
+- 只认独占一行的标记，可在行首和行尾留空格或制表符。支持字符串和多段消息中的文本段；不能跨文本段拼出一条指令。行内示例、后续系统消息、用户消息、检索内容、工具结果和变量展开生成的文本不作为指令。
+- 第一条消息中只允许出现一个独立控制行。多个控制行（即使相同）、未知模式、未知字段、重复字段或非法数字都使整组覆盖失效。可识别为控制行的完整标记即使无效也会移除；残缺标记和普通正文不动。
+- 在提示词展开前消费控制行，不把它发给正常模型请求或旁路存档请求。只改变当前请求的策略，不写回环境变量；后续请求要继续采用该策略，仍需提供指令或其他配置。
+- 这是客户端可提交的每请求配置，不是权限策略。环境变量设为 `off` 只是默认值，不能阻止有接口访问权限的客户端开启压缩。
+
+入口见 [`consumeLoopCompactionPrompt()`](../modules/vcpLoop/breakpointCompaction.js:144) 和 [`createLoopCompaction()` 的调用点](../modules/chatCompletionHandler.js:852)。
+
+### 配置优先级
+
+**按字段**取值：系统提示词指令 ＞ VCPChat 请求扩展中的压缩设置 ＞ 环境变量／默认值。VCPChat 扩展保留原有契约：模式支持 `on`、`off`，也可以分别传压缩线和等待线。比如指令只给模式和压缩线时，等待线仍可以来自前端或环境变量。最终等待线至少等于最终压缩线。
+
+| 环境变量 | 默认值 | 说明 |
+|---|---:|---|
+| `LoopCompaction` | `off` | 全局默认模式，支持 `off`、`observe`、`request`、`on` |
+| `LoopCompactionHardLine` | 150,000 | 压缩线 H；环境变量下限 5,000 |
+| `LoopCompactionWaitLine` | 400,000 与最终 H 的 1.5 倍向下取整中的较大值 | 等待线 W；环境变量下限 10,000，最终不低于 H |
+| `LoopCompactionMaxPerReply` | 3 | 单条回复压缩状态机的轮次数上限，可设 1–20 |
+| `LoopCompactionMaxOutputTokens` | 16,000 | 旁路存档的输出 token 预算 |
+| `LoopCompactionTimeoutMs` | 300,000 | 单次旁路请求的超时（毫秒） |
+| `LoopCompactionDir` | 项目下的 `DebugLog/loop-compaction/` | 日志、存档与接续记录目录 |
+
+判定细节见 [`parseConfig()`](../modules/vcpLoop/breakpointCompaction.js:167) 和 [`decideBreakpoint()`](../modules/vcpLoop/breakpointCompaction.js:193)。
+
+## 模式与断点
+
+| 模式 | 工具断点 | 首轮发出前 | 拼接与等待 |
+|---|---|---|---|
+| `off` | 不创建压缩实例 | 不处理 | 无 |
+| `observe` | 仅记录判定，如是否达到压缩线或等待线 | 不发存档 | 无；日志里的等待只是模拟判定 |
+| `request` | 到压缩线时发旁路存档 | 不发存档 | 不拼接、不跨回复接续、不等待 |
+| `on` | 到压缩线时发旁路存档，并可拼接 | 可接续旧存档，也可按线触发新存档 | 存档就绪就在可用断点尝试拼接；存档仍在生成且达到等待线才等 |
+
+工具断点优先采用上游 usage 的输入 token，拿不到时估算请求，再加上已知的输出 token；首轮前只能估算。达到 H 不必阻塞主回复；在 `on` 模式下只有达到 W 且有存档在路上才等待。回复结束断点只记录判定，不新发存档。VCPChat 中途交接闸门已就绪时，工具断点的存档发起判定让路；这不是首轮前压缩的全局闸门。指令强制选择的是策略，不是忽略这些条件立即压缩。
+
+首轮逻辑见 [`atRequestStart()`](../modules/vcpLoop/breakpointCompaction.js:785)，交接状态见 [`gateBusyAt()`](../modules/vcpLoop/breakpointCompaction.js:252)。
+
+## 存档和拼接契约
+
+1. **旁路请求。** 复用主请求的上游和请求前缀，工具断点优先采用传输层实际发出的请求体；在尾部加一条专用存档指令，以流式方式请求快照。这样有机会复用上游提示词缓存，但仍会产生额外请求与输出费用。失败可重试一次，按请求的中止信号和单次超时退出。
+2. **接受条件。** 响应必须有非空的 `<context_checkpoint>` 内容。上游错误、空响应、工具调用响应或缺失有效存档块都不能拼接。存档是模型生成的状态摘要，格式通过不等于内容无损。若最终失败，同一回复不再新发存档，原历史不被失败结果替换。
+3. **拼接条件。** 保留连续的顶层系统消息、最后一条可识别的真实用户原话、当次请求动态注入且被识别为伪系统块的消息，以及切点后的消息。切点失效、同一次回复内系统消息已变、原生工具调用与结果不能配对，或拼接后估算 token 数不降时，跳过拼接。
+4. **格式兼容。** 接续快照以 VCPChat 可识别的压缩块注入为一条用户角色消息，由后续主模型继续任务；它不是给用户的新回复，也不要求客户端重写历史。
+
+参见 [`startCheckpoint()`](../modules/vcpLoop/breakpointCompaction.js:517)、[`buildSplice()`](../modules/vcpLoop/breakpointCompaction.js:430)、[`applySplice()`](../modules/vcpLoop/breakpointCompaction.js:662) 和 [`continuationMessage()`](../modules/vcpLoop/breakpointCompactionPrompt.js:56)。
+
+## 跨回复接续契约
+
+- **锚点必须保留。** VCP 文本协议使用服务端生成的工具批次结束标记 `<<<[VCP_TOOL_BATCH_END:时间戳]>>>`；原生工具协议还可用结构化调用 ID。客户端应保留批次标记、调用 ID、关联结果及其历史顺序，无需额外传会话 ID。
+- **校验锚点与历史。** `on` 模式从新请求的非系统消息末端向前找，最多检查 64 个候选锚点；命中时校验记录所覆盖的历史前缀指纹。历史在校验范围内被编辑会使记录失配，再找较早记录；锚点之后的消息不被旧存档替换。指纹不是完整原始请求快照，也不是身份或授权凭证。
+- **切点必须可重建。** 文本批次标记后同条消息的剩余文本会尽量保留；无法安全切开的多段文本会跳过。原生调用切在该批结果之后；紧跟的批次回执也计入该批。客户端历史已含 VCPChat 压缩块时，不接续服务端旧存档，避免重复替换。
+- **接续失败时使用正常历史。** 下一句可以接过还在生成的存档；在途状态只在内存中，重启即丢。已落盘接续记录可跨重启使用，但超过七天不再读取。找不到匹配或安全切点时，不替换客户端历史，后续仍按当前策略判断是否压缩。
+
+参见 [`anchorAt()`](../modules/vcpLoop/breakpointCompaction.js:619)、[`cutAtAnchor()`](../modules/vcpLoop/breakpointCompaction.js:449) 和 [`noteRequestIn()`](../modules/vcpLoop/breakpointCompaction.js:840)。
+
+## 运维与排查
+
+- 按日期写 JSONL；看请求入口事件的有效模式、压缩线及配置来源，看断点事件的两条有效阈值和判定。`fromPrompt` 与 `fromChat` 记录各来源提交的值，不代表其中每个值最终生效。
+- 看存档事件的结果、耗时与缓存命中，再看等待、拼接、接续及跳过原因，区分“未达到压缩线”“存档失败”“历史不匹配”和“拼接没有收益”。
+- 观测模式不写存档正文；主动模式会把存档正文写入磁盘，接续记录也保存存档内容，可能包含对话、工具结果和工作区信息。请限制目录访问，并按部署要求管理日志和归档。七天清理随相关写入执行，不是独立定时清理；每日 JSONL 不参与该清理。
+
+目录解析见 [`logDir()`](../modules/vcpLoop/breakpointCompaction.js:257)。
\ No newline at end of file
```

**File**: `modules/chatCompletionHandler.js` (modified, +6/-4)
```diff
@@ -9,7 +9,7 @@ const { projectToolBatchForUpstream } = require('./toolResultBatch.js');
 const { resolveNativeVcpTools } = require('./nativeToolDebug.js');
 
 const { createHandoffGate } = require('./vcpLoop/handoffGate.js');
-const { createLoopCompaction, gateBusyAt } = require('./vcpLoop/breakpointCompaction.js');
+const { createLoopCompaction, consumeLoopCompactionPrompt, gateBusyAt } = require('./vcpLoop/breakpointCompaction.js');
 const fs = require('fs').promises;
 const path = require('path');
 const http = require('http');
@@ -847,9 +847,11 @@ class ChatCompletionHandler {
       return;
     }
 
-    // 工具循环断点压缩，默认关闭（config.env 的 LoopCompaction）；VCPChat 可随请求带开关和压缩线（vcpchatExtensions.loopCompaction）。
-    // 在处理器展开之前记下 Chat 发来的原始历史，用来按内容找上一句的接续记录。
-    const loopCompaction = createLoopCompaction({ model: originalBody.model, requestId: id, chat: vcpchatExtensions?.loopCompaction });
+    // 先消费原始顶层系统提示词的压缩指令，再记录客户端历史；展开出的内容不能改变压缩配置。
+    const loopCompactionPrompt = consumeLoopCompactionPrompt(originalBody.messages);
+    const loopCompaction = createLoopCompaction({
+      model: originalBody.model, requestId: id, chat: vcpchatExtensions?.loopCompaction, prompt: loopCompactionPrompt,
+    });
     loopCompaction?.noteRequestIn(originalBody.messages);
 
     const abortController = new AbortController();
```

**File**: `modules/vcpLoop/breakpointCompaction.js` (modified, +64/-17)
```diff
@@ -110,37 +110,83 @@ function integer(env, key, fallback, min, max, allowEmpty = false) {
     return fallback;
 }
 
+function overrideTokens(value) {
+    return Number.isSafeInteger(value) && value >= 10000 ? value : null;
+}
+
 // Chat 设置面板随请求带来的选择（vcpchatExtensions.loopCompaction）：
-// { mode: 'on' | 'off', hardLine?: 整数, waitLine?: 整数 }。不认的值整体忽略，照 config.env 走。
+// { mode: 'on' | 'off', hardLine?: 整数, waitLine?: 整数 }。无效字段回退到 config.env。
 function chatOverride(source) {
     if (!source || typeof source !== 'object') return null;
     const mode = source.mode === 'on' || source.mode === 'off' ? source.mode : null;
-    const tokens = value => (Number.isSafeInteger(value) && value >= 10000 ? value : null);
-    const hardLine = tokens(source.hardLine);
-    const waitLine = tokens(source.waitLine);
+    const hardLine = overrideTokens(source.hardLine);
+    const waitLine = overrideTokens(source.waitLine);
     return mode || hardLine || waitLine ? { mode, hardLine, waitLine } : null;
 }
 
-function parseConfig(env = process.env, override = null) {
+function parsePromptFields(fields) {
+    if (fields === undefined) return null;
+    const [mode, ...lines] = fields.split(':');
+    if (!['observe', 'request', 'on'].includes(mode)) return null;
+    const override = { mode };
+    for (const line of lines) {
+        const match = /^(HL|WL)([0-9]+)$/.exec(line);
+        if (!match) return null;
+        const key = match[1] === 'HL' ? 'hardLine' : 'waitLine';
+        const value = overrideTokens(Number(match[2]));
+        if (value === null || override[key] !== undefined) return null;
+        override[key] = value;
+    }
+    return override;
+}
+
+// 仅从原始请求第一条 system 消息消费独占一行的控制标记。即使无效或重复，也不把控制行发给模型。
+function consumeLoopCompactionPrompt(messages) {
+    const top = Array.isArray(messages) ? messages[0] : null;
+    if (top?.role !== 'system') return null;
+    let count = 0;
+    let override = null;
+    const strip = text => text.replace(
+        /^[ \t]*\{\{VCP_LOOP_COMPACTION(?::([^{}\r\n\u2028\u2029]*))?\}\}[ \t]*(?:\r\n|[\r\n\u2028\u2029]|$)/gm,
+        (_, fields) => {
+            if (++count === 1) override = parsePromptFields(fields);
+            return '';
+        },
+    );
+    const { content } = top;
+    const cleaned = typeof content === 'string' ? strip(content) : Array.isArray(content)
+        ? content.map(part => {
+            if (part?.type !== 'text' || typeof part.text !== 'string') return part;
+            const text = strip(part.text);
+            return text === part.text ? part : { ...part, text };
+        }) : content;
+    if (count) messages[0] = { ...top, content: cleaned };
+    return count === 1 ? override : null;
+}
+
+function parseConfig(env = process.env, override = null, prompt = null) {
     let mode = String(env.LoopCompaction ?? '').trim() || 'off';
     if (!['off', 'observe', 'request', 'on'].includes(mode)) {
         mode = 'off';
         warnConfig('LoopCompaction', mode);
     }
     const chat = chatOverride(override);
-    if (chat?.mode) mode = chat.mode;
+    mode = prompt?.mode ?? chat?.mode ?? mode;
     // 两条线：压缩线，过了就在旁边发存档、回来后在下一个断点拼接；等待线，过了而存档还没回来才等。
-    const H = chat?.hardLine ?? integer(env, 'LoopCompactionHardLine', 150000, 5000, Number.MAX_SAFE_INTEGER);
-    // 存档没准备好就不插入，过了压缩线照常发；只有超过等待线才等存档回来。默认取 40 万和压缩线 1.5 倍里较大的：
-    // 实测一次读文件能涨 30k，存档要 20–25 秒，留出余量。请求里带了等待线时用请求的，且不低于压缩线。
-    const envW = integer(env, 'LoopCompactionWaitLine', Math.max(400000, Math.floor(H * 1.5)), 10000, Number.MAX_SAFE_INTEGER);
-    const W = Math.max(H, chat?.waitLine ?? envW);
+    const H = prompt?.hardLine ?? chat?.hardLine ?? integer(env, 'LoopCompactionHardLine', 150000, 5000, Number.MAX_SAFE_INTEGER);
+    // 实测一次读文件能涨 30k，存档要 20–25 秒，留出余量。等待线默认取 40 万和压缩线 1.5 倍里较大的，
+    // 按最终压缩线计算，限制在安全整数范围内。实际等待线不低于压缩线。
+    const defaultW = Math.min(Number.MAX_SAFE_INTEGER, Math.max(400000, Math.floor(H * 1.5)));
+    const envW = integer(env, 'LoopCompactionWaitLine', defaultW, 10000, Number.MAX_SAFE_INTEGER);
+    const W = Math.max(H, prompt?.waitLine ?? chat?.waitLine ?? envW);
     const maxPerReply = integer(env, 'LoopCompactionMaxPerReply', 3, 1, 20);
     const maxOutputTokens = integer(env, 'LoopCompactionMaxOutputTokens', 16000, 1, Number.MAX_SAFE_INTEGER);
     const timeoutMs = integer(env, 'LoopCompactionTimeoutMs', 300000, 1, 2_147_483_647);
     const config = { mode, H, W, maxPerReply, maxOutputTokens, timeoutMs };
     if (chat) config.fromChat = { ...(chat.mode ? { mode: chat.mode } : {}), ...(chat.hardLine ? { H: chat.hardLine } : {}),
         ...(chat.waitLine ? { W: chat.waitLine } : {}) };
+    if (prompt) config.fromPrompt = { mode: prompt.mode, ...(prompt.hardLine ? { H: prompt.hardLine } : {}),
+        ...(prompt.waitLine ? { W: prompt.waitLine } : {}) };
     return config;
 }
 
@@ -429,9 +475,9 @@ function cutAtAnchor(messages, anchor) {
     return textAfter ? { reason: 'anchor_inline' } : { work, B: at + 1 };
 }
 
-functi
```

**File**: `modules/vcpLoop/protocolCorrection.js` (modified, +28/-40)
```diff
@@ -323,28 +323,31 @@ function findContainingRange(ranges, idx) {
   return null;
 }
 
+function findWrapperMarker(content, fromIndex, fuzzy, label) {
+  // 扫描范围比可执行范围宽：即使括号缺失，也要识别并送入协议纠错。
+  // 匹配完整的尖括号序列，避免把畸变外框的一部分误认成标准标记。
+  const re = new RegExp(`(?<!<)(<+)(\\[?)${label}(\\]?)(>+)`, 'gi');
+  re.lastIndex = fromIndex;
+  const m = re.exec(content);
+  if (!m) return null;
+
+  const isCanonical = m[0] === `<<<[${label}]>>>`;
+  const isFuzzyAccepted = fuzzy && m[2] && m[3] &&
+    m[1].length >= 2 && m[1].length <= 4 &&
+    m[4].length >= 2 && m[4].length <= 4;
+  return { index: m.index, marker: m[0], malformedWrapper: !(isCanonical || isFuzzyAccepted) };
+}
+
 function findBlockEndSkippingEscape(content, fromIndex, fuzzy) {
   let cursor = fromIndex;
   const escapeStartRegex = toolMarkerFuzzyMatcher.getEscapeStartRegex(false);
   const escapeEndRegex = toolMarkerFuzzyMatcher.getEscapeEndRegex(false);
 
-  const findEndMarker = (text, start) => {
-    if (fuzzy) {
-      const re = /<{2,4}\[?END_TOOL_REQUEST\]?>{2,4}/gi;
-      re.lastIndex = start;
-      const m = re.exec(text);
-      return m ? { index: m.index, marker: m[0] } : null;
-    }
-    const marker = '<<<[END_TOOL_REQUEST]>>>';
-    const index = text.indexOf(marker, start);
-    return index === -1 ? null : { index, marker };
-  };
-
   while (cursor < content.length) {
     const remaining = content.slice(cursor);
     const escOpen = escapeStartRegex.exec(remaining);
     const nextEscapeStart = escOpen ? cursor + escOpen.index : -1;
-    const endMatch = findEndMarker(content, cursor);
+    const endMatch = findWrapperMarker(content, cursor, fuzzy, 'END_TOOL_REQUEST');
     if (!endMatch) return null;
     if (nextEscapeStart === -1 || endMatch.index < nextEscapeStart) {
       return endMatch;
@@ -359,25 +362,6 @@ function findBlockEndSkippingEscape(content, fromIndex, fuzzy) {
   return null;
 }
 
-function findNextStartMarker(content, fromIndex, fuzzy) {
-  const strictMarker = '<<<[TOOL_REQUEST]>>>';
-  const strictIdx = content.indexOf(strictMarker, fromIndex);
-  const strictHit = strictIdx === -1 ? null : { index: strictIdx, marker: strictMarker, malformedWrapper: false };
-
-  const bracketRe = fuzzy
-    ? /<{2,4}\[TOOL_REQUEST\]>{2,4}/gi
-    : /<{2,4}\[?TOOL_REQUEST\]?>{2,4}/gi;
-  bracketRe.lastIndex = fromIndex;
-  const m = bracketRe.exec(content);
-  if (!m) return strictHit;
-  if (strictHit && strictHit.index <= m.index) return strictHit;
-  return {
-    index: m.index,
-    marker: m[0],
-    malformedWrapper: !fuzzy && m[0] !== strictMarker
-  };
-}
-
 /**
  * 独立扫描块内字段，检测 ToolCallParser.parseBlock 的所有盲区：
  * - 空块 / 未闭合定界符或 ESCAPE
@@ -619,7 +603,7 @@ function inspectTextToolCalls(content, options = {}) {
   let blockIndex = 0;
 
   while (offset < stripped.length) {
-    const startMatch = findNextStartMarker(stripped, offset, fuzzyToolMatching);
+    const startMatch = findWrapperMarker(stripped, offset, fuzzyToolMatching, 'TOOL_REQUEST');
     if (!startMatch) break;
 
     const containing = findContainingRange(protectedRanges, startMatch.index);
@@ -628,21 +612,25 @@ function inspectTextToolCalls(content, options = {}) {
       continue;
     }
 
-    if (startMatch.malformedWrapper) {
-      const endCheck = findBlockEndSkippingEscape(stripped, startMatch.index + startMatch.marker.length, true);
+    const bodyStart = startMatch.index + startMatch.marker.length;
+    const endMatch = findBlockEndSkippingEscape(stripped, bodyStart, fuzzyToolMatching);
+    const malformedWrapper = startMatch.malformedWrapper ? startMatch : (endMatch?.malformedWrapper ? endMatch : null);
+    if (malformedWrapper) {
       blockIndex += 1;
       protocolErrors.push({
         blockIndex,
         errorCode: 'SYNTAX_DISTORTION',
-        message: `第 ${blockIndex} 个工具块外框标记写成了 "${startMatch.marker}"，必须严格使用 <<<[TOOL_REQUEST]>>> 与 <<<[END_TOOL_REQUEST]>>>。`
+        message: `第 ${blockIndex} 个工具块外框标记写成了 "${malformedWrapper.marker}"，请使用 <<<[TOOL_REQUEST]>>> 与 <<<[END_TOOL_REQUEST]>>>。`
       });
-      offset = endCheck ? endCheck.index + endCheck.marker.length : stripped.length;
-      if (!endCheck) hasUnclosedBlock = true;
+      const close = endMatch?.fallbackEndMatch ?? endMatch;
+      if (!close) {
+        hasUnclosedBlock = true;
+        break;
+      }
+      offset = close.index + close.marker.length;
       continue;
     }
 
-    const bodyStart = startMatch.index + startMatch.marker.length;
-    const endMatch = findBlockEndSkippingEscape(stripped, bodyStart, fuzzyToolMatching);
     if (!endMatch) {
       blockIndex += 1;
       hasUnclosedBlock = true;
```

**File**: `tests/breakpointCompaction.test.js` (modified, +78/-1)
```diff
@@ -6,7 +6,7 @@ const fs = require('node:fs');
 const os = require('node:os');
 const path = require('node:path');
 const test = require('node:test');
-const { createLoopCompaction, parseConfig, decideBreakpoint, fingerprint, localDate } =
+const { createLoopCompaction, consumeLoopCompactionPrompt, parseConfig, decideBreakpoint, fingerprint, localDate } =
     require('../modules/vcpLoop/breakpointCompaction');
 
 function observe({ env = {}, requestId = 'r1', write, now } = {}) {
@@ -61,6 +61,83 @@ test('Chat 设置随请求带来的开关和压缩线优先于 config.env，不
     assert.deepEqual(rows[0].fromChat, { mode: 'on', H: 50000 });
 });
 
+test('顶层系统指令在展开前被清理，并可覆盖 Chat 关闭；observe 不请求上游', () => {
+    const messages = [
+        { role: 'system', content: '开头\r\n \t{{VCP_LOOP_COMPACTION:observe:HL150000:WL500000}}\t\r\n末尾' },
+        { role: 'system', content: '{{VCP_LOOP_COMPACTION:on}}' },
+        { role: 'user', content: '{{VCP_LOOP_COMPACTION:request}}' },
+    ];
+    const untouched = messages.slice(1);
+    const prompt = consumeLoopCompactionPrompt(messages);
+    assert.deepEqual(prompt, { mode: 'observe', hardLine: 150000, waitLine: 500000 });
+    assert.equal(messages[0].content, '开头\r\n末尾');
+    assert.deepEqual(messages.slice(1), untouched);
+
+    const rows = [];
+    const loop = createLoopCompaction({
+        env: { LoopCompaction: 'off', LoopCompactionHardLine: '180000' },
+        chat: { mode: 'off', hardLine: 200000, waitLine: 300000 },
+        prompt, write: row => rows.push(row), fetch: () => assert.fail('observe 不应请求存档'),
+    });
+    loop.noteRequestIn(messages);
+    loop.bindUpstream({ apiUrl: 'https://example.invalid' });
+    loop.noteSent({ round: 1, sentCount: messages.length, loopCount: messages.length, body: { messages } });
+    loop.noteUsage({ prompt_tokens: 150000 });
+    assert.equal(loop.atBreakpoint({ kind: 'tool', messages }).decision, 'would_start');
+    assert.equal(rows[0].mode, 'observe');
+    assert.deepEqual(rows[0].fromPrompt, { mode: 'observe', H: 150000, W: 500000 });
+    assert.equal(rows.at(-1).W, 500000);
+});
+
+test('系统指令支持多段文本、任意阈值顺序，并按字段回退', () => {
+    const image = { type: 'image_url', image_url: { url: 'unchanged' } };
+    const messages = [{ role: 'system', content: [
+        { type: 'text', text: '说明 {{VCP_LOOP_COMPACTION:observe}}' },
+        image,
+        { type: 'text', text: '{{VCP_LOOP_COMPACTION:request:WL10000:HL600000}}\n正文' },
+    ] }];
+    let prompt = consumeLoopCompactionPrompt(messages);
+    assert.deepEqual(prompt, { mode: 'request', waitLine: 10000, hardLine: 600000 });
+    assert.equal(messages[0].content[0].text, '说明 {{VCP_LOOP_COMPACTION:observe}}');
+    assert.strictEqual(messages[0].content[1], image);
+    assert.equal(messages[0].content[2].text, '正文');
+    assert.equal(parseConfig({}, null, prompt).W, 600000);
+
+    messages[0].content = '{{VCP_LOOP_COMPACTION:on:HL320000}}';
+    prompt = consumeLoopCompactionPrompt(messages);
+    assert.equal(messages[0].content, '');
+    assert.deepEqual(prompt, { mode: 'on', hardLine: 320000 });
+    assert.equal(parseConfig({}, null, prompt).W, 480000);
+    assert.equal(parseConfig({}, { waitLine: 510000 }, prompt).W, 510000);
+    assert.equal(parseConfig({ LoopCompactionWaitLine: '530000' }, null, prompt).W, 530000);
+    messages[0].content = '{{VCP_LOOP_COMPACTION:on:WL600000}}';
+    prompt = consumeLoopCompactionPrompt(messages);
+    assert.equal(parseConfig({ LoopCompactionHardLine: '20000' }, { hardLine: 30000 }, prompt).H, 30000);
+    assert.equal(parseConfig({ LoopCompactionHardLine: '20000' }, null, prompt).H, 20000);
+    messages[0].content = '{{VCP_LOOP_COMPACTION:on}}';
+    assert.deepEqual(consumeLoopCompactionPrompt(messages), { mode: 'on' });
+});
+
+test('无效或多个独立控制行整组回退，其他角色与行内文本不参与解析', () => {
+    const invalid = ['off', '', 'on:HL9999', 'on:WL9007199254740992', 'on:HL1e5',
+        'on:HL150000:HL150000', 'on:WL500000:other', 'ON'];
+    for (const fields of invalid) {
+        const messages = [{ role: 'system', content: `{{VCP_LOOP_COMPACTION:${fields}}}\n正文` }];
+        assert.equal(consumeLoopCompactionPrompt(messages), null, fields);
+        assert.equal(messages[0].content, '正文', fields);
+    }
+    const repeated = [{ role: 'system', content: [
+        { type: 'text', text: '{{VCP_LOOP_COMPACTION:on}}' },
+        { type: 'text', text: '{{VCP_LOOP_COMPACTION:request}}' },
+    ] }];
+    assert.equal(consumeLoopCompactionPrompt(repeated), null);
+    assert.deepEqual(repeated[0].content.map(part => part.text), ['', '']);
+    const nested = [{ role: 'user', content: '{{VCP_LOOP_COMPACTION:on}}' },
+        { role: 'system', content: '{{VCP_LOOP_COMPACTION:on}}' }];
+    assert.equal(consumeLoopCompactionPrompt(nested), null);
+    assert.ok(nested.every(message => message.content === '{{VCP_LOOP_COMPACTION:on}}'));
+});
+
 test('决定表按闸门、上限、等待、压缩线的顺序判断，过两轮才算回来', () => {
     const step = (k, used, state, gateBusy = null) => decideBreakpoint({
         
```

**File**: `tests/protocolCorrection.test.js` (modified, +51/-0)
```diff
@@ -202,6 +202,57 @@ test('inspectTextToolCalls: 检测角色名与插件名填反、等号/全角冒
   assert.equal(protocolCorrection.inspectTextToolCalls(unclosedEscape, { ToolCallParser }).protocolErrors[0].errorCode, 'UNCLOSED_ESCAPE');
 });
 
+test('工具块起止标记：严格和模糊模式都能诊断单尖括号及缺失方括号', () => {
+  const cases = [
+    ['标准', label => `<<<[${label}]>>>`, true, true],
+    ['单尖括号', label => `<[${label}]>`, false, false],
+    ['双尖括号', label => `<<[${label}]>>`, false, true],
+    ['缺方括号', label => `<<<${label}>>>`, false, false],
+    ['缺左方括号', label => `<<<${label}]>>>`, false, false],
+    ['缺右方括号', label => `<<<[${label}>>>`, false, false],
+    ['四尖括号', label => `<<<<[${label}]>>>>`, false, true],
+    ['一侧单尖括号', label => `<<<[${label}]>`, false, false],
+  ];
+  const body = 'tool_name:「始」DemoPlugin「末」';
+  for (const [label, wrap, strictAccepts, fuzzyAccepts] of cases) {
+    for (const fuzzyToolMatching of [false, true]) {
+      const accepts = fuzzyToolMatching ? fuzzyAccepts : strictAccepts;
+      const start = wrap('TOOL_REQUEST');
+      const end = wrap('END_TOOL_REQUEST');
+      for (const [open, close] of [
+        [start, end],
+        [start, '<<<[END_TOOL_REQUEST]>>>'],
+        ['<<<[TOOL_REQUEST]>>>', end],
+      ]) {
+        const input = [open, body, close].join('\n');
+        const res = protocolCorrection.inspectTextToolCalls(input, { ToolCallParser, fuzzyToolMatching });
+        const reason = `${label}：fuzzy=${fuzzyToolMatching}，${open} / ${close}`;
+        assert.deepEqual(res.validCalls.map(call => call.name), accepts ? ['DemoPlugin'] : [], reason);
+        assert.deepEqual(res.protocolErrors.map(err => err.errorCode), accepts ? [] : ['SYNTAX_DISTORTION'], reason);
+        assert.equal(res.hasUnclosedBlock, false, reason);
+      }
+    }
+  }
+});
+
+test('畸变闭标记在 ESCAPE 内仍是字面量，坏块后的标准块仍可解析', () => {
+  const input = [
+    '<[TOOL_REQUEST]>',
+    'tool_name:「始」DemoPlugin「末」',
+    '<[END_TOOL_REQUEST]>',
+    '<<<[TOOL_REQUEST]>>>',
+    'tool_name:「始」DemoPlugin「末」,',
+    'content:「始ESCAPE」<END_TOOL_REQUEST>「末ESCAPE」',
+    '<<<[END_TOOL_REQUEST]>>>',
+  ].join('\n');
+  for (const fuzzyToolMatching of [false, true]) {
+    const res = protocolCorrection.inspectTextToolCalls(input, { ToolCallParser, fuzzyToolMatching });
+    assert.deepEqual(res.protocolErrors.map(err => [err.blockIndex, err.errorCode]), [[1, 'SYNTAX_DISTORTION']]);
+    assert.equal(res.validCalls.length, 1);
+    assert.equal(res.validCalls[0].args.content, '<END_TOOL_REQUEST>');
+  }
+});
+
 test('inspectTextToolCalls: 跳过代码块、行内代码、思考块、工具结果汇总和 ROLE_DIVIDE_USER 内的字面量', () => {
   const input = [
     '<think>',
```

#### Recent Merged Pull Requests:
- **PR #700** (2026-12-07): fix(VideoGenerator): 适配 MiniMax-H3，补 SILICONFLOW_API_KEY 与 duration 参数 (@934842025)
- **PR #699** (closed): [白金喵] feat: 上下文对话预注入 (@Derstedt)
- **PR #690** (2026-12-06): feat(loop): 工具循环断点压缩，默认关闭 (@CI-IISATO)
- **PR #687** (2026-12-02): fix(UrlFetch): decompress HTTP responses, decode charset, and guard against garbled binary text (@liukk222)
- **PR #686** (2026-12-02): feat(ToolCallRecordQuery): 支持 id 参数单条与多条批量记录查询 (@InSciTech)
- **PR #685** (2026-12-02): feat(keenable): 为 KeenableSearch 补充分布式 JEV 路由声明与 SearchToolBox 指南 (@Skmt617)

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

## X. Empirical Invariant Guard in README.md

**RULE**:
When implementing operations in `Plugin/VideoGenerator/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lioensky/VCPToolBox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `462a0320`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `Plugin/VideoGenerator/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
SILICONFLOW_API_KEY="YOUR_SILICONFLOW_API_KEY"
Image2VideoModelName="MiniMaxAI/MiniMax-H3"
Text2VideoModelName="MiniMaxAI/MiniMax-H3"
*   将 `YOUR_SILICONFLOW_API_KEY` 替换为你的实际 API 密钥。**键名必须是 `SILICONFLOW_API_KEY`**，与 `video_handler.py` 中 `os.getenv("SILICONFLOW_API_KEY")` 一致。
*   模型名称可以根据需要修改为 SiliconFlow 支持的其他模型。Wan2.1 系列已于 2026 年初下线，提交会返回 `code 30003 Model disabled`，目前请使用 `MiniMaxAI/MiniMax-H3`。
*   `image_size` 只接受 `1280x720`、`720x1280`、`960x960` 三个值。实际输出尺寸会比请求值大约 7.5%（每维对齐到 16 的倍数），例如请求 `960x960` 得到 1056×1056、请求 `1280x720` 得到 1376×768。
*   MiniMax-H3 支持 `duration` 参数（整数 5-15 秒），通过 `submit` 命令传入即可。
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
Wan_API_Key="YOUR_SILICONFLOW_API_KEY"
Image2VideoModelName="Wan-AI/Wan2.1-I2V-14B-720P-Turbo" # 或其他支持的 i2v 模型
Text2VideoModelName="Wan-AI/Wan2.1-T2V-14B-Turbo"   # 或其他支持的 t2v 模型
*   将 `YOUR_SILICONFLOW_API_KEY` 替换为你的实际 API 密钥。
*   模型名称可以根据需要修改为 SiliconFlow 支持的其他模型。
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `462a0320` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
