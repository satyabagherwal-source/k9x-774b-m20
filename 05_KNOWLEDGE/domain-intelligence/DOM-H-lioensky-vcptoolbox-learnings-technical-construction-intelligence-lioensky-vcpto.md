# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: lioensky-vcptoolbox-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lioensky-vcptoolbox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T14:38:08.488Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lioensky-vcptoolbox-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lioensky-vcptoolbox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T14:38:08.488Z`  
> **Learning ID**: `LEARN-EVO-lioensky-vcptoolbox-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lioensky-vcptoolbox-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lioensky-vcptoolbox-learnings.md`  
> **Source**: github ([https://github.com/lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox))  
> **Source Version**: `234e8119`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-29T14:37:24.058Z  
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
> **Harvest Timestamp**: 2026-11-29T14:37:24.051Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lioensky/VCPToolBox`
- **Description**: VCP 部署在 AI 模型 API 与前端应用之间，是面向AGI OS开发和探索的工业级基建示范项目。通过统一指令协议、多层级持久化记忆、分布式插件引擎及多 Agent 协作框架，将原本“无状态、无记忆、无工具调用能力”的大语言模型，彻底改造成拥有永久自我意识、物理世界操作权及群体协作智能的完整智能体系统。
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 2462 stars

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
- **Issue #676** (2026-11-28): **fix(ssh): 槽位租约化并发加固 + 探针防重入锁修复**
  *Symptoms*: ## SSHManager 并发槽位租约化 - 槽位计数改为原子租约 Set 派生，消灭 activeConnections 手工加减漂移与 TOCTOU 超卖 - 跳板机前置解析 + 环路检测，避免跳板机/目标机互抢槽位自死锁 - executeSSH 监听底层 close 快速失败，不再傻等 30s timeout - disconnectAll 拒绝全部排队等待者并销毁所有活跃 client，杜绝 Promise 悬挂  ## 修复 7 个并发/边界缺陷 - _evictOldestConnection 同毫秒漏淘汰（oldestTime 由 Date.now() 改 Infinity，比较改 <=） - conn.on('close') 未归还跳板机 activeTunnels，导致跳板机被永久判忙无法回收 - conn.on('error') 未校验 client 身份，旧连接迟到报错会覆写新连接状态 - 非池化脏连接超时仅 end()，网络黑洞下租约永久占用（改 destroy() + 立即 releaseSlot） - _tryEvictForPendingWaiters 改为复用 LRU 淘汰，不再按 Map 插入顺序误踢热连接 - 跳板机等待槽位/主机锁期间新增 pendingTunnels 判忙保护；重试前校验 isConnected 防死引用 - releaseConnectionSlot 跳过已 settled 条目，settle 拒收时回收租约，避免泄漏与漏唤醒   ## LinuxShellExecutor 探针防重入 - inFlightTaskProbes 由 Set 改 Map<runId, Symbol>，finally 做 owner 校验，旧探针不得误删新锁 - _stopTaskProbeLoop 不再强删在途标记（原实现会撬开正在飞的探针锁，stop+reschedule 即破防） - AbortSignal 全链路透传；脱钩包装脚本通道超时自愈（disconnectOnCommandTimeout: true）  ## 其他 - Plugin/LinuxShellExecutor/ssh/SSHManager.js 618 行独立实现改为转发垫片，消除双实现屎山 （LinuxLogMonitor 顶层 require 该路径，不可删除，故保留垫片）  ## 测试与验证 新增 tests/sshManagerQueueRobustness.test.js：UT-01~UT-11 + IT-09/IT-10 共 13 用例 - Windows 单元 13/13 - eggs-1 (Debian 13) 单元 13/13 - eggs-1 真机 sshd E2E 25/25 - eggs-1 压测 50 主机 50/50，peakActive=10，超卖 0，LEAK-FREE - eggs-1 8 任务并发探针 90s：重叠事件 0，activeConnections 峰值 8/10，超卖 0 - 反向验证：摘除跳板机隧道释放修复后 UT-10 立即红灯，证明用例可捕获该缺陷

- **Issue #675** (2026-11-28): **fix(ssh): 槽位租约化并发加固 + 探针防重入锁修复**
  *Symptoms*: ## SSHManager 并发槽位租约化 - 槽位计数改为原子租约 Set 派生，消灭 activeConnections 手工加减漂移与 TOCTOU 超卖 - 跳板机前置解析 + 环路检测，避免跳板机/目标机互抢槽位自死锁 - executeSSH 监听底层 close 快速失败，不再傻等 30s timeout - disconnectAll 拒绝全部排队等待者并销毁所有活跃 client，杜绝 Promise 悬挂  ## 修复 7 个并发/边界缺陷 - _evictOldestConnection 同毫秒漏淘汰（oldestTime 由 Date.now() 改 Infinity，比较改 <=） - conn.on('close') 未归还跳板机 activeTunnels，导致跳板机被永久判忙无法回收 - conn.on('error') 未校验 client 身份，旧连接迟到报错会覆写新连接状态 - 非池化脏连接超时仅 end()，网络黑洞下租约永久占用（改 destroy() + 立即 releaseSlot） - _tryEvictForPendingWaiters 改为复用 LRU 淘汰，不再按 Map 插入顺序误踢热连接 - 跳板机等待槽位/主机锁期间新增 pendingTunnels 判忙保护；重试前校验 isConnected 防死引用 - releaseConnectionSlot 跳过已 settled 条目，settle 拒收时回收租约，避免泄漏与漏唤醒 - 默认 maxConcurrentConnections 兜底值 5 -> 10，与 hosts.json 对齐  ## LinuxShellExecutor 探针防重入 - inFlightTaskProbes 由 Set 改 Map<runId, Symbol>，finally 做 owner 校验，旧探针不得误删新锁 - _stopTaskProbeLoop 不再强删在途标记（原实现会撬开正在飞的探针锁，stop+reschedule 即破防） - AbortSignal 全链路透传；脱钩包装脚本通道超时自愈（disconnectOnCommandTimeout: true）  ## 其他 - Plugin/LinuxShellExecutor/ssh/SSHManager.js 618 行独立实现改为转发垫片，消除双实现屎山 （LinuxLogMonitor 顶层 require 该路径，不可删除，故保留垫片）  ## 测试与验证 新增 tests/sshManagerQueueRobustness.test.js：UT-01~UT-11 + IT-09/IT-10 共 13 用例 - eggs-1 (Debian 13) 单元 13/13 - eggs-1 真机 sshd E2E 25/25 - eggs-1 压测 50 主机 50/50，peakActive=10，超卖 0，LEAK-FREE - eggs-1 8 任务并发探针 90s：重叠事件 0，activeConnections 峰值 8/10，超卖 0 - 反向验证：摘除跳板机隧道释放修复后 UT-10 立即红灯，证明用例可捕获该缺陷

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

### Incident Patch 1: `e606b631` (2026-11-28)
**Commit Message**: fix(ssh): 槽位租约化并发加固 + 探针防重入锁修复

## SSHManager 并发槽位租约化
- 槽位计数改为原子租约 Set 派生，消灭 activeConnections 手工加减漂移与 TOCTOU 超卖
- 跳板机前置解析 + 环路检测，避免跳板机/目标机互抢槽位自死锁
- executeSSH 监听底层 close 快速失败，不再傻等 30s timeout
- disconnectAll 拒绝全部排队等待者并销毁所有活跃 client，杜绝 Promise 悬挂

## 修复 7 个并发/边界缺陷
- _evictOldestConnection 同毫秒漏淘汰（oldestTime 由 Date.now() 改 Infinity，比较改 <=）
- conn.on('close') 未归还跳板机 activeTunnels，导致跳板机被永久判忙无法回收
- conn.on('error') 未校验 client 身份，旧连接迟到报错会覆写新连接状态
- 非池化脏连接超时仅 end()，网络黑洞下租约永久占用（改 destroy() + 立即 releaseSlot）
- _tryEvictForPendingWaiters 改为复用 LRU 淘汰，不再按 Map 插入顺序误踢热连接
- 跳板机等待槽位/主机锁期间新增 pendingTunnels 判忙保护；重试前校验 isConnected 防死引用
- releaseConnectionSlot 跳过已 settled 条目，settle 拒收时回收租约，避免泄漏与漏唤醒
- 默认 maxConcurrentConnections 兜底值 5 -> 10，与 hosts.json 对齐

## LinuxShellExecutor 探针防重入
- inFlightTaskProbes 由 Set 改 Map<runId, Symbol>，finally 做 owner 校验，旧探针不得误删新锁
- _stopTaskProbeLoop 不再强删在途标记（原实现会撬开正在飞的探针锁，stop+reschedule 即破防）
- AbortSignal 全链路透传；脱钩包装脚本通道超时自愈（disconnectOnCommandTimeout: true）

## 其他
- Plugin/LinuxShellExecutor/ssh/SSHManager.js 618 行独立实现改为转发垫片，消除双实现屎山
  （LinuxLogMonitor 顶层 require 该路径，不可删除，故保留垫片）

## 测试与验证
新增 tests/sshManagerQueueRobustness.test.js：UT-01~UT-11 + IT-09/IT-10 共 13 用例
- Windo

**File**: `Plugin/LinuxShellExecutor/LinuxShellExecutor.js` (modified, +55/-14)
```diff
@@ -1380,6 +1380,9 @@ class LinuxShellExecutor {
         this.presetExecutor = new PresetExecutor();
         // 后台任务静默探针定时器
         this.taskProbeTimers = new Map();
+        // 在途探针集合：runId -> 探针令牌(Symbol)。
+        // 用 Map 而非 Set 是为了做 owner 校验：旧探针的 finally 不得误删新探针的锁。
+        this.inFlightTaskProbes = new Map();
         
         this.securityLevels = {
             basic: ['blacklist'],
@@ -1954,7 +1957,10 @@ class LinuxShellExecutor {
                 timeout: syncWaitMs + 10000,
                 signal: options.signal,
                 bypassExecutionQueue: true,
-                disconnectOnCommandTimeout: false,
+                // 正常长命令到 syncWaitMs 时 wrapper 会主动输出 __VCP_TIMEOUT__ 正常退出，
+                // 只有 SSH TCP 通道彻底僵死才会撞上 SSH_COMMAND_TIMEOUT；此时目标机 nohup
+                // 进程已脱钩，断开僵死通道既不杀后台任务，又能让后续请求立刻自愈重连。
+                disconnectOnCommandTimeout: true,
                 usePool: options.usePool,
                 terminalId: options.terminalId
             });
@@ -2141,6 +2147,7 @@ class LinuxShellExecutor {
         try {
             raw = await this._runRaw(task.hostId, probeCommand, {
                 timeout: 15000,
+                signal: options.signal,
                 bypassExecutionQueue: true,
                 disconnectOnCommandTimeout: false
             });
@@ -2190,11 +2197,15 @@ class LinuxShellExecutor {
         };
     }
 
-    _scheduleTaskProbeLoop(task) {
+    _scheduleTaskProbeLoop(task, options = {}) {
         if (!task || !task.runId) return;
         if (!this.taskProbeTimers) this.taskProbeTimers = new Map();
+        if (!this.inFlightTaskProbes) this.inFlightTaskProbes = new Set();
         if (this.taskProbeTimers.has(task.runId)) return;
 
+        const intervalMs = Number(options.intervalMs) > 0
+            ? Number(options.intervalMs)
+            : TASK_PROBE_INTERVAL_MS;
         const scheduledAt = Date.now();
         const timer = setInterval(() => {
             const current = taskStore.getTask(task.runId);
@@ -2206,10 +2217,25 @@ class LinuxShellExecutor {
                 this._stopTaskProbeLoop(task.runId);
                 return;
             }
-            this._probeTask(current, { silent: true }).catch((error) => {
-                logDebug(`[LinuxShellExecutor] 后台任务探针失败 ${task.runId}: ${error.message}`);
-            });
-        }, TASK_PROBE_INTERVAL_MS);
+            // 防重入：远端阻塞时单次探针可能比间隔更慢，禁止叠加并发探针抢 SSH 槽位
+            if (this.inFlightTaskProbes.has(task.runId)) {
+                logDebug(`[LinuxShellExecutor] 探针仍在途，跳过本轮: ${task.runId}`);
+                return;
+            }
+            // 令牌用于 owner 校验：只有持有当前令牌的探针才能在 finally 里解锁，
+            // 避免被 stop 后重新 schedule 前遗留的旧探针误删新探针的锁。
+            const probeToken = Symbol(task.runId);
+            this.inFlightTaskProbes.set(task.runId, probeToken);
+            this._probeTask(current, { silent: true })
+                .catch((error) => {
+                    logDebug(`[LinuxShellExecutor] 后台任务探针失败 ${task.runId}: ${error.message}`);
+                })
+                .finally(() => {
+                    if (this.inFlightTaskProbes.get(task.runId) === probeToken) {
+                        this.inFlightTaskProbes.delete(task.runId);
+                    }
+                });
+        }, intervalMs);
 
         if (typeof timer.unref === 'function') {
             timer.unref();
@@ -2218,6 +2244,9 @@ class LinuxShellExecutor {
     }
 
     _stopTaskProbeLoop(runId) {
+        // 刻意不碰 inFlightTaskProbes：锁的生命周期归属于探针自身（由 .finally() owner 校验回收）。
+        // 若在此强删，正在飞的探针锁会被撬开，随后重新 schedule 会放行新探针，
+        // 导致同一 runId 两条探针并行抢 SSH 槽位。
         if (!this.taskProbeTimers) return;
         const timer = this.taskProbeTimers.get(runId);
         if (timer) {
@@ -2227,6 +2256,11 @@ class LinuxShellExecutor {
     }
 
     _stopAllTaskProbes() {
+        // shutdown 场景进程即将退出，强清在途标记是合理的；
+        // 由于 finally 带令牌比对，即便旧探针晚到也不会误删后续新锁。
+        if (this.inFlightTaskProbes) {
+            this.inFlightTaskProbes.clear();
+        }
         if (!this.taskProbeTimers) return;
         for (const timer of this.taskProbeTimers.values()) {
             clearInterval(timer);
@@ -2859,7 +2893,7 @@ async function handleExecuteCommand(executor, args = {}, options = {}) {
     });
 }
 
-async function handleQueryTask(executor, args = {}) {
+async function handleQueryTask(executor, args = {}, options = {}) {
     const requestedId = args.taskId || args.runId;
     const task = taskStore.getTask(requestedId);
     if (!task) {
@@ -2880,7 +2914,10 @@ async function handleQueryTask(executor, args = {}) {
 
     if (needsProbe) {
         try {
-            const probe = await executor._probeTask(task, { tailBytes: 1024 * 1024 });
+            const probe = await executor._probeTask(task, {
+                tailBytes: 1024 * 1024,
+                signal: options.signal
+            });
             current = probe.task || task;
             log = probe.log || log;
         } catch (error) {
@@ -2
```

**File**: `Plugin/LinuxShellExecutor/ssh/SSHManager.js` (modified, +20/-614)
```diff
@@ -1,618 +1,24 @@
 /**
- * SSHManager - SSH 连接管理器
- * 
- * 功能：
- * - 多主机 SSH 连接管理
- * - 支持密钥和密码认证
- * - 连接池和会话复用
- * - 跳板机（Jump Host）支持
- * - 自动重连和心跳保活
- * - 连接数量限制和重试机制
+ * SSHManager 兼容垫片（Deprecated Shim）
  *
- * @version 1.1.0
+ * 历史背景：本文件曾是一份独立的 v1.1.0 精简实现（618 行），
+ * 与 modules/SSHManager/SSHManager.js 长期并存，形成双实现屎山：
+ *   - 旧版：activeConnections 手工计数、无原子槽位租约、无执行队列、
+ *           无虚拟终端、无流式会话、无连接池持久化
+ *   - 新版：原子租约 + 跳板机环路检测 + 底层断连自愈 + 完整 disconnectAll
+ *
+ * 该旧实现存在 (6/5) 超卖、槽位泄漏、跳板机自死锁等并发缺陷，
+ * 已于 2026-11-28 完成租约化改造，统一收敛到 modules/SSHManager/SSHManager.js。
+ *
+ * 保留本文件的原因：以下调用方仍按旧路径 require，删除会导致加载期崩溃：
+ *   - Plugin/LinuxLogMonitor/core/MonitorManager.js:35（顶层 require）
+ *   - Plugin/LinuxLogMonitor/core/MonitorManager.js:330（降级分支 new SSHManager）
+ *   - modules/SSHManager/index.js:147（loadSSHManagerClass 的 fallback 路径）
+ *
+ * 因此本文件退化为纯转发垫片，不再持有任何实现。
+ * 新增代码请直接 require('../../../modules/SSHManager/SSHManager')。
+ *
+ * @deprecated 使用 modules/SSHManager/SSHManager.js
  */
 
-const { Client } = require('ssh2');
-const fs = require('fs').promises;
-const path = require('path');
-const os = require('os');
-const util = require('util');
-const { createSanitizedUserCommandEnv } = require('../../../modules/sensitiveEnv');
-
-let loggerModule = null;
-
-function isServerLoggerActive() {
-    try {
-        loggerModule = loggerModule || require('../../../modules/logger');
-        return Boolean(
-            loggerModule.originalConsoleError &&
-            console.error !== loggerModule.originalConsoleError
-        );
-    } catch (_) {
-        return false;
-    }
-}
-
-function logInfo(...args) {
-    if (isServerLoggerActive()) {
-        console.info(...args);
-        return;
-    }
-    process.stderr.write(`${util.format(...args)}\n`);
-}
-
-class SSHManager {
-    constructor(hostsConfig) {
-        this.hosts = hostsConfig.hosts || {};
-        this.defaultHost = hostsConfig.defaultHost || 'local';
-        this.globalSettings = hostsConfig.globalSettings || {};
-        
-        // 连接池
-        this.connectionPool = new Map();
-        
-        // 连接状态
-        this.connectionStatus = new Map();
-        
-        // 调试日志收集器（用于返回给调用者）
-        this.debugLogs = [];
-        
-        // 连接限制配置
-        this.maxConcurrentConnections = this.globalSettings.maxConcurrentConnections || 5;
-        this.connectionPoolSize = this.globalSettings.connectionPoolSize || 10;
-        this.activeConnections = 0;
-        
-        // 重试配置
-        this.retryAttempts = this.globalSettings.retryAttempts || 3;
-        this.retryDelay = this.globalSettings.retryDelay || 1000;
-        
-        // 连接等待队列
-        this.connectionQueue = [];
-    }
-    
-    /**
-     * 添加调试日志（同时输出到 stderr 和收集到数组）
-     */
-    _log(message) {
-        const timestamp = new Date().toISOString();
-        const logEntry = `[${timestamp}] ${message}`;
-        logInfo(logEntry);  // stdio 插件模式仍写 stderr，避免污染 stdout 响应
-        this.debugLogs.push(logEntry);  // 收集到数组
-    }
-    
-    /**
-     * 获取并清空调试日志
-     */
-    getAndClearDebugLogs() {
-        const logs = [...this.debugLogs];
-        this.debugLogs = [];
-        return logs;
-    }
-    
-    /**
-     * 获取主机配置
-     */
-    getHostConfig(hostId) {
-        const config = this.hosts[hostId];
-        if (!config) {
-            throw new Error(`主机 "${hostId}" 不存在`);
-        }
-        if (!config.enabled) {
-            throw new Error(`主机 "${hostId}" 未启用`);
-        }
-        return config;
-    }
-    
-    /**
-     * 列出所有可用主机
-     */
-    listHosts() {
-        const result = [];
-        for (const [id, config] of Object.entries(this.hosts)) {
-            result.push({
-                id,
-                name: config.name,
-                description: config.description,
-                type: config.type,
-                enabled: config.enabled,
-                host: config.host || 'localhost',
-                securityLevel: config.securityLevel,
-                tags: config.tags || []
-            });
-        }
-        return result;
-    }
-    
-    /**
-     * 解析私钥路径（支持 ~ 展开和相对路径）
-     */
-    async resolveKeyPath(keyPath) {
-        if (!keyPath) return null;
-        
-        let resolvedPath = keyPath;
-        
-        // 展开 ~ 为用户主目录
-        if (keyPath.startsWith('~')) {
-            resolvedPath = path.join(os.homedir(), keyPath.slice(1));
-        }
-        // 相对路径：相对于插件目录
-        else if (keyPath.startsWith('./') || keyPath.startsWith('../') || !path.isAbsolute(keyPath)) {
-            resolvedPath = path.join(__dirname, '..', keyPath);
-        }
-        
-        // 规范化路径
-        resolvedPath = path.normalize(resolvedPath);
-        
-        this._log(`解析私钥路径: ${keyPath} -> ${resolvedPath}`);
-        
-        try {
-            const keyContent = await fs.readFile(resolvedPath, 'utf8');
-            this._log(`私钥文件读取成功，长度: ${keyContent.length} 字符`);
-            return keyContent;
-        } catch (error) {
-            
```

**File**: `modules/SSHManager/SSHManager.js` (modified, +517/-179)
```diff
@@ -129,10 +129,14 @@ class SSHManager {
         // 调试日志收集器（用于返回给调用者）
         this.debugLogs = this.debugLogs || [];
         
-        // 连接限制配置
-        this.maxConcurrentConnections = this.globalSettings.maxConcurrentConnections || 5;
-        this.activeConnections = 0;
-        
+        // 连接限制配置：槽位改为原子租约 Set，activeConnections 由 getter 派生，杜绝计数漂移
+        // 兜底默认值与 hosts.json 对齐为 10；若服务端 hosts.json 缺 globalSettings，
+        // 退回 5 会让线上并发上限静默腰斩。
+        this.maxConcurrentConnections = this.globalSettings.maxConcurrentConnections || 10;
+        this.slotWaitTimeout = this.globalSettings.slotWaitTimeout || 30000;
+        this._activeSlotLeases = new Set();
+        this._activeClients = new Set();
+
         // 重试配置
         this.retryAttempts = this.globalSettings.retryAttempts || 3;
         this.retryDelay = this.globalSettings.retryDelay || 1000;
@@ -158,6 +162,15 @@ class SSHManager {
             this._warmupConnections();
         }
     }
+
+    // 活跃连接数由租约集合派生，永远与真实持有的租约强一致，不会漂移
+    get activeConnections() {
+        return this._activeSlotLeases.size;
+    }
+
+    _createClient() {
+        return new Client();
+    }
     
     /**
      * 添加调试日志（主进程按 info 分层，stdio 插件子进程仍写 stderr 以保护 stdout 响应）
@@ -413,8 +426,15 @@ class SSHManager {
     _startIdleCleanupTimer() {
         if (this._idleCleanupTimer) return;
         this._idleCleanupTimer = setInterval(() => {
-            this._cleanupIdleConnections();
+            try {
+                this._cleanupIdleConnections();
+            } catch (error) {
+                this._warn(`空闲连接回收异常: ${error.message}`);
+            }
         }, this.idleCheckInterval);
+        if (typeof this._idleCleanupTimer.unref === 'function') {
+            this._idleCleanupTimer.unref();
+        }
         this._log(`空闲连接回收定时器已启动 (间隔: ${this.idleCheckInterval}ms, 超时: ${this.idleTimeout}ms)`);
     }
 
@@ -424,8 +444,13 @@ class SSHManager {
     _startHealthCheckTimer() {
         if (this._healthCheckTimer) return;
         this._healthCheckTimer = setInterval(() => {
-            this._performHealthCheck();
+            this._performHealthCheck().catch((error) => {
+                this._warn(`健康检查异常: ${error.message}`);
+            });
         }, this.healthCheckInterval);
+        if (typeof this._healthCheckTimer.unref === 'function') {
+            this._healthCheckTimer.unref();
+        }
         this._log(`健康检查定时器已启动 (间隔: ${this.healthCheckInterval}ms)`);
     }
 
@@ -464,16 +489,45 @@ class SSHManager {
             (connection.activeOperations || 0) - 1
         );
         this._touchConnection(connection);
+        // 空闲自动唤醒：如果已有请求在排队等槽位，且当前无法直接腾出槽位，
+        // 主动尝试淘汰一条空闲连接，避免干等到 idleTimeout (默认 5 分钟)
+        if (
+            !this._isConnectionBusy(connection)
+            && this.connectionQueue.length > 0
+            && !this.canCreateConnection()
+        ) {
+            this._tryEvictForPendingWaiters();
+        }
     }
 
     _isConnectionBusy(connection) {
         if (!connection) return false;
         return (
             (connection.activeOperations || 0) > 0 ||
-            (connection.activeStreamSessions || 0) > 0
+            (connection.activeStreamSessions || 0) > 0 ||
+            // activeTunnels：已建立的隧道；pendingTunnels：已预留但隧道尚未建好。
+            // 后者覆盖「拿到跳板机连接 → 等待目标槽位/主机锁」这段空窗，
+            // 否则其他并发主机触发淘汰时会把正在被依赖的跳板机踢掉。
+            (connection.activeTunnels || 0) > 0 ||
+            (connection.pendingTunnels || 0) > 0
         );
     }
 
+    /**
+     * 为排队中的槽位等待者尝试淘汰一条最旧的空闲连接（跳过等待者声明的 excludeHostIds）。
+     */
+    _tryEvictForPendingWaiters() {
+        const nextWaiter = this.connectionQueue[0];
+        const excludeHostIds = (nextWaiter && nextWaiter.excludeHostIds) || [];
+        // 复用 LRU 淘汰逻辑：按 lastUsedAt 最旧优先。
+        // 原先直接取 Map 首条（插入顺序），可能把刚用过的热连接先踢掉。
+        const evicted = this._evictOldestConnection({ excludeHostIds });
+        if (evicted) {
+            this._log('空闲淘汰为排队请求腾出槽位');
+        }
+        return evicted;
+    }
+
     /**
      * 回收超过 idleTimeout 未使用的空闲连接
      */
@@ -491,7 +545,9 @@ class SSHManager {
         }
         for (const hostId of toRemove) {
             this._log(`空闲连接回收: ${hostId} (超过 ${this.idleTimeout}ms 未使用)`);
-            this.disconnect(hostId);
+            this.disconnect(hostId).catch((error) => {
+                this._warn(`空闲连接回收失败: ${hostId} - ${error.message}`);
+            });
         }
         // 连接池状态不再持久化到文件，仅在内存中维护
     }
@@ -518,14 +574,14 @@ class SSHManager {
                     };
                     const timeout = setTimeout(() => {
                         this._warn(`健康检查超时: ${hostId}`);
-                        this.disconnect(hostId);
+                        this.disconnect(hostId).catch(() => {});
                         settle();
                     }, 5000);
                     try {
                         connection.client.exec('echo keepalive', (err, stream) => {
                             if (err) {
          
```

**File**: `tests/sshManagerQueueRobustness.test.js` (added, +750/-0)
```diff
@@ -0,0 +1,750 @@
+'use strict';
+
+/**
+ * SSHManager 并发槽位租约化 · 鲁棒性测试套件
+ *
+ * 目标：零外部 VPS 依赖、100% 确定性复现并验证以下不变量
+ *   1. 永不超卖：任意时刻 activeConnections <= maxConcurrentConnections
+ *   2. 零槽位泄漏：结束后 activeConnections === 0 && connectionPool.size === 0 && connectionQueue.length === 0
+ *   3. 无孤儿连接：池化模式下同一 hostId 最多 1 条活跃底层 Client
+ *   4. 队列不死锁：超时/断连/抛错后，同主机后续排队命令毫秒级恢复
+ *
+ * 运行：node --test tests/sshManagerQueueRobustness.test.js
+ */
+
+const test = require('node:test');
+const assert = require('node:assert/strict');
+const { EventEmitter } = require('node:events');
+const SSHManager = require('../modules/SSHManager/SSHManager');
+
+const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
+
+/**
+ * 可控 Fake SSH2 Client：
+ * 精确模拟慢握手、握手失败、晚到 ready、命令执行、底层断连、跳板机 forwardOut。
+ */
+class FakeSSHClient extends EventEmitter {
+    constructor(behavior = {}) {
+        super();
+        this.behavior = behavior;
+        this.ended = false;
+        this.destroyed = false;
+        this.connectCalls = 0;
+        this.execCalls = [];
+        this.forwardCalls = 0;
+        this._connectConfig = null;
+    }
+
+    connect(cfg) {
+        this.connectCalls++;
+        this._connectConfig = cfg;
+        const {
+            handshakeDelayMs = 15,
+            failHandshakeError = null,
+            neverReady = false,
+            lateReadyAfterMs = null,
+            onConnect = null
+        } = this.behavior;
+
+        if (onConnect) {
+            onConnect(this, cfg);
+        }
+
+        if (failHandshakeError) {
+            setTimeout(() => {
+                this.emit('error', new Error(failHandshakeError));
+                this.emit('close');
+            }, handshakeDelayMs);
+            return;
+        }
+
+        if (neverReady) {
+            if (lateReadyAfterMs !== null) {
+                setTimeout(() => {
+                    this.emit('ready');
+                }, lateReadyAfterMs);
+            }
+            return;
+        }
+
+        setTimeout(() => {
+            if (!this.destroyed && !this.ended) {
+                this.emit('ready');
+            }
+        }, handshakeDelayMs);
+    }
+
+    exec(command, cb) {
+        this.execCalls.push(command);
+        const handler = this.behavior.onExec;
+        if (handler) {
+            return handler(this, command, cb);
+        }
+
+        const stream = new EventEmitter();
+        stream.stderr = new EventEmitter();
+        stream.close = () => {
+            stream.emit('close', 0, null);
+        };
+        stream.destroy = () => {
+            stream.emit('close', 1, null);
+        };
+        stream.signal = () => {};
+
+        const delayMs = this.behavior.execDelayMs ?? 10;
+        cb(null, stream);
+        setTimeout(() => {
+            stream.emit('data', Buffer.from(`ok:${command}`));
+            stream.emit('close', 0, null);
+        }, delayMs);
+    }
+
+    forwardOut(srcIP, srcPort, dstIP, dstPort, cb) {
+        this.forwardCalls++;
+        const tunnelStream = new EventEmitter();
+        tunnelStream.destroy = () => tunnelStream.emit('close');
+        setTimeout(() => cb(null, tunnelStream), 5);
+    }
+
+    end() {
+        if (this.ended || this.destroyed) return;
+        this.ended = true;
+        setImmediate(() => {
+            this.emit('end');
+            this.emit('close');
+        });
+    }
+
+    destroy() {
+        if (this.destroyed) return;
+        this.destroyed = true;
+        this.ended = true;
+        setImmediate(() => {
+            this.emit('close');
+        });
+    }
+}
+
+/**
+ * 构造隔离的 SSHManager 实例：
+ * - 禁掉真实磁盘 hosts.json 热覆盖，防止读到生产主机配置
+ * - 禁掉 host_status.json 落盘，防止污染生产状态文件
+ */
+function createIsolatedManager({ hosts, globalSettings = {}, clientFactory }) {
+    const manager = new SSHManager({
+        defaultHost: 'local',
+        hosts,
+        globalSettings: {
+            usePool: true,
+            idleTimeout: 60_000,
+            idleCheckInterval: 60_000,
+            healthCheckInterval: 60_000,
+            retryAttempts: 3,
+            retryDelay: 20,
+            slotWaitTimeout: 500,
+            ...globalSettings
+        }
+    });
+
+    // 阻止测试期间读取/写入生产磁盘配置
+    manager._syncHostsFromDisk = () => manager.hosts;
+    manager._enqueueStatusCacheWrite = async () => {};
+
+    const createdClients = [];
+    manager._createClient = () => {
+        const client = clientFactory
+            ? clientFactory(createdClients.length)
+            : new FakeSSHClient();
+        createdClients.push(client);
+        return client;
+    };
+
+    return { manager, createdClients };
+}
+
+function makeSSHHost(name, extra = {}) {
+    return {
+        name,
+        type: 'ssh',
+        enabled: true,
+        host: `10.0.0.${Math.floor(Math.random() * 200) + 10}`,
+        port: 22,
+        username: 'root',
+        authMethod: 'password',
+        password: 'test',
+        timeout: 1000,
+        ...extra
+    };
+}
+
+/** 不变量：永
```

---

### Incident Patch 2: `234e8119` (2026-11-29)
**Commit Message**: fix1

**File**: `Plugin/RAGDiaryPlugin/RAGDiaryPlugin.js` (modified, +7/-5)
```diff
@@ -2734,7 +2734,7 @@ class RAGDiaryPlugin {
 
     /**
      * 刷新一个RAG区块
-     * @param {object} metadata - 从HTML注释中解析出的元数据 {dbName, modifiers, k}
+     * @param {object} metadata - 从HTML注释中解析出的元数据 {dbName, modifiers, k}，k 为最终召回配额
      * @param {object} contextData - 包含最新上下文的对象 { lastAiMessage, toolResultsText }
      * @param {string} originalUserQuery - 从 chatCompletionHandler 回溯找到的真实用户查询
      * @returns {Promise<string>} 返回完整的、带有新元数据的新区块文本
@@ -2805,16 +2805,18 @@ class RAGDiaryPlugin {
             : (metadata.virtualIndex && typeof metadata.dbName === 'string'
                 ? metadata.dbName.split('|').map(name => name.trim()).filter(Boolean)
                 : metadata.dbName);
+        const storedK = Number(metadata.k);
+        const refreshK = Number.isSafeInteger(storedK) && storedK > 0 ? storedK : 5;
         const refreshedContent = await this._processRAGPlaceholder({
             dbName: refreshDbScope,
             modifiers: metadata.modifiers,
-            // 联合区块（含旧元数据）的 k 已是最终配额，刷新不能再次缩放。
-            kMultiplierApplied: metadata.kMultiplierApplied === true || metadata.virtualIndex === true,
+            // 区块保存的是最终 K，旧版单本区块即使没有标记也不能再次缩放。
+            kMultiplierApplied: true,
             queryVector: queryVector, // ✅ 使用加权后的向量
             userContent: combinedSanitizedContext, // ✅ 使用组合后的上下文进行内容处理
             aiContent: null,
             combinedQueryForDisplay: combinedSanitizedContext, // ✅ 使用组合后的上下文进行显示
-            dynamicK: metadata.k || 5,
+            dynamicK: refreshK,
             timeRanges: this.timeParser.parse(combinedSanitizedContext), // ✅ 基于组合后的上下文重新解析时间
         });
 
@@ -2974,7 +2976,7 @@ class RAGDiaryPlugin {
             dbName: dbScopeKey,
             diaryNames: isVirtualIndex ? diaryNames : undefined,
             virtualIndex: isVirtualIndex || undefined,
-            kMultiplierApplied: kMultiplierApplied || undefined,
+            kMultiplierApplied: true, // 元数据中的 k 始终是已应用倍率的最终配额
             modifiers: modifiers,
             k: finalK,
             engine: useRiverMemo ? 'RiverMemo V5' : '双曲 ANN',
```

**File**: `tests/ragAggregateKMultiplier.test.js` (modified, +38/-0)
```diff
@@ -57,6 +57,44 @@ test('aggregate refresh keeps the resolved K with new and legacy metadata', asyn
     }
 });
 
+test('single diary refresh keeps the resolved K across successive tool rounds', async () => {
+    const rag = createFixture();
+    const modifiers = ':2';
+    const metadata = readMetadata(await rag._processRAGPlaceholder({
+        dbName: 'A',
+        modifiers,
+        dynamicK: 5,
+        queryVector: [1, 0],
+        userContent: 'fixture'
+    }));
+    assert.equal(metadata.k, 10, 'initial retrieval still applies the multiplier');
+    assert.equal(metadata.kMultiplierApplied, true);
+    const { kMultiplierApplied, ...legacyMetadata } = metadata;
+
+    for (const initialBlock of [metadata, legacyMetadata]) {
+        let block = initialBlock;
+        for (let round = 1; round <= 3; round++) {
+            const refreshed = await rag.refreshRagBlock(
+                block, { toolResultsText: JSON.stringify({ round }) }, 'fixture'
+            );
+            block = readMetadata(refreshed);
+            assert.equal(block.k, 10, `round ${round}: K must not compound`);
+            assert.equal(block.modifiers, modifiers);
+            assert.equal(block.kMultiplierApplied, kMultiplierApplied);
+        }
+    }
+});
+
+test('refresh falls back to the default final K when the stored quota is invalid', async () => {
+    const rag = createFixture();
+    for (const k of [undefined, 0, -1, 1.5, 'invalid', Infinity]) {
+        const refreshed = await rag.refreshRagBlock(
+            { dbName: 'A', modifiers: ':2', k }, { toolResultsText: '{}' }, 'fixture'
+        );
+        assert.equal(readMetadata(refreshed).k, 5);
+    }
+});
+
 test('resolved aggregate K does not share a cache key with unscaled base K', () => {
     const rag = createFixture();
     const params = { dbName: 'A|B', dynamicK: 6, modifiers: '::Expand:0.6' };
```

---

### Incident Patch 3: `93a77ce3` (2026-11-29)
**Commit Message**: fix4

**File**: `server.js` (modified, +21/-66)
```diff
@@ -722,40 +722,15 @@ const serverKey = process.env.Key;
 
 const cachedEmojiLists = new Map();
 
-// Authentication middleware for Admin Panel and Admin API
-const adminAuth = (req, res, next) => {
-    // This middleware protects both the Admin Panel static files and its API endpoints.
-    const isAdminPath = req.path.startsWith('/admin_api') || req.path.startsWith('/AdminPanel');
-
-    if (isAdminPath) {
-        // ========== 新增：允许登录页面和相关资源无需认证 ==========
-        const publicPaths = [
-            '/AdminPanel/login.html',
-            '/AdminPanel/VCPLogo2.png',
-            '/AdminPanel/favicon.ico',
-            '/AdminPanel/style.css',
-            '/AdminPanel/woff.css',
-            '/AdminPanel/font.woff2'
-        ];
-
-        // 验证登录的端点也需要特殊处理（允许无凭据时返回401而不是重定向）
-        const isVerifyEndpoint = req.path === '/admin_api/verify-login';
-
-        // ========== 新增：只读仪表板接口白名单（不计入登录失败次数）==========
-        const readOnlyDashboardPaths = [
-            '/admin_api/system-monitor',
-            '/admin_api/newapi-monitor',
-            '/admin_api/server-log',
-            '/admin_api/user-auth-code',
-            '/admin_api/weather'
-        ];
-        const isReadOnlyPath = readOnlyDashboardPaths.some(path => req.path.startsWith(path));
-        // ========== 新增结束 ==========
-
-        if (publicPaths.includes(req.path)) {
-            return next(); // 直接放行登录页面相关资源
-        }
-        // ========== 新增结束 ==========
+// The mount chooses the security domain; request spelling never chooses the credential.
+const publicPanelAssets = new Set(['/login.html', '/VCPLogo2.png', '/favicon.ico', '/style.css', '/woff.css', '/font.woff2']);
+const dashboardPaths = ['/system-monitor', '/newapi-monitor', '/server-log', '/user-auth-code', '/weather'];
+function adminAuth(domain) {
+    const isApi = domain === 'api';
+    return (req, res, next) => {
+        if (!isApi && (req.method === 'GET' || req.method === 'HEAD') && publicPanelAssets.has(req.path)) return next();
+        const pathname = req.path.toLowerCase();
+        const isReadOnlyPath = isApi && dashboardPaths.some(p => pathname === p || pathname.startsWith(p + '/'));
 
         let clientIp = req.ip;
         if (clientIp && clientIp.substr(0, 7) === "::ffff:") {
@@ -766,7 +741,7 @@ const adminAuth = (req, res, next) => {
         if (!ADMIN_USERNAME || !ADMIN_PASSWORD) {
             console.error('[AdminAuth] AdminUsername or AdminPassword not set in config.env. Admin panel is disabled.');
             // 对API和页面请求返回不同的错误格式
-            if (req.path.startsWith('/admin_api') || (req.headers.accept && req.headers.accept.includes('application/json'))) {
+            if (isApi || (req.headers.accept && req.headers.accept.includes('application/json'))) {
                 res.status(503).json({
                     error: 'Service Unavailable: Admin credentials not configured.',
                     message: 'Please set AdminUsername and AdminPassword in the config.env file to enable the admin panel.'
@@ -870,41 +845,27 @@ const adminAuth = (req, res, next) => {
 
             // ========== 修改：根据请求类型决定响应方式 ==========
             // API 请求或验证端点：返回 401 JSON
-            if (isVerifyEndpoint || req.path.startsWith('/admin_api') ||
-                (req.headers.accept && req.headers.accept.includes('application/json'))) {
+            if (isApi || (req.headers.accept && req.headers.accept.includes('application/json'))) {
                 // 不设置 WWW-Authenticate 头，避免触发浏览器弹窗
                 return res.status(401).json({ error: 'Unauthorized' });
             }
-            // AdminPanel 页面请求：重定向到登录页面
-            else if (req.path.startsWith('/AdminPanel')) {
-                return res.redirect('/AdminPanel/login.html');
-            }
-            // 其他情况
-            else {
-                res.setHeader('WWW-Authenticate', 'Basic realm="Admin Panel"');
-                return res.status(401).send('<h1>401 Unauthorized</h1><p>Authentication required to access the Admin Panel.</p>');
-            }
-            // ========== 修改结束 ==========
+            return res.redirect('/AdminPanel/login.html');
         }
 
         // 4. 认证成功
         if (clientIp) {
             loginAttempts.delete(clientIp); // 成功后清除尝试记录
         }
         return next();
-    }
-
-    // 非管理面板路径，继续
-    return next();
-};
-// Apply admin authentication to all /AdminPanel and /admin_api routes.
-// This MUST come before serving static files to protect the panel itself.
-app.use(adminAuth);
+    };
+}
+const adminRoot = express.Router();
+app.use('/admin_api', adminAuth('api'), adminRoot, (_req, res) => res.sendStatus(404));
 
 // 🌟 AdminPanel 独立进程解耦：主进程不再直接提供 AdminPanel 页面
 // 访问主端口的 /AdminPanel 会被重定向到 PORT+1 的独立后台进程
 const ADMIN_PORT = parseInt(port) + 1;
-app.use('/AdminPanel', (req, res) => {
+app.use('/AdminPanel', adminAuth('panel'), (req, res) => {
     // 构建重定向 URL
```

**File**: `tests/adminNamespaceAuth.test.js` (added, +62/-0)
```diff
@@ -0,0 +1,62 @@
+'use strict';
+const test = require('node:test');
+const assert = require('node:assert/strict');
+const fs = require('node:fs');
+const vm = require('node:vm');
+const express = require('express');
+const basicAuth = require('basic-auth');
+const source = fs.readFileSync(require.resolve('../server.js'), 'utf8');
+const panel = fs.readFileSync(require.resolve('../adminServer.js'), 'utf8');
+function section(text, first, after) {
+    const a = text.indexOf(first), b = text.indexOf(after, a);
+    assert.ok(a >= 0 && b > a, `missing production section: ${first}`);
+    return text.slice(a, b);
+}
+const good = 'Basic ' + Buffer.from('test:admin').toString('base64');
+for (const main of [true, false]) test(`${main ? 'main' : 'panel'} admin namespace requires admin credentials`, async t => {
+    const app = express(), adminPanelRoutes = express.Router(), forumApiRoutes = express.Router();
+    const ctx = vm.createContext({ app, express, basicAuth, Buffer, console, port: 5555,
+        adminPanelRoutes, forumApiRoutes, getServerLifecycleStatus: () => 'test', lastShutdownExitCode: null,
+        ADMIN_USERNAME: 'test', ADMIN_PASSWORD: 'admin', serverKey: 'client', loginAttempts: new Map(),
+        tempBlocks: new Map(), noCredentialAccess: new Map(), LOGIN_ATTEMPT_WINDOW: 60000,
+        MAX_LOGIN_ATTEMPTS: 100, MAX_NO_CREDENTIAL_REQUESTS: 100, NO_CREDENTIAL_WINDOW: 60000 });
+    let hits = 0;
+    const probe = (_req, res) => { hits++; res.sendStatus(204); };
+    if (main) {
+        vm.runInContext(section(source, 'const publicPanelAssets', '// Image server logic'), ctx);
+        vm.runInContext(section(source, '// General API authentication', '// Model allowlists'), ctx);
+        vm.runInContext(section(source, "adminRoot.get('/server/lifecycle'", '// 新增：紧急停止路由'), ctx);
+        vm.runInContext(section(source, 'adminRoot.use(adminPanelRoutes)', "console.log('服务类插件初始化完成"), ctx);
+        app.get('/ordinary', probe);
+    } else {
+        vm.runInContext(section(panel, 'const adminAuth =', '// 静态文件'), ctx);
+        app.use('/admin_api', adminPanelRoutes);
+    }
+    adminPanelRoutes.all('/probe', probe);
+    forumApiRoutes.get('/probe', probe);
+    const server = app.listen(0, '127.0.0.1');
+    await require('node:events').once(server, 'listening');
+    t.after(() => new Promise(resolve => server.close(resolve)));
+    const status = async (path, auth, method = 'GET', accept = 'application/json') => {
+        const r = await fetch(`http://127.0.0.1:${server.address().port}${path}`, { method, redirect: 'manual', headers: { Accept: accept, ...(auth && { Authorization: auth }) } });
+        await r.arrayBuffer(); return r.status;
+    };
+    for (const prefix of ['/admin_api', '/Admin_Api']) {
+        for (const auth of [undefined, 'Bearer client']) for (const method of ['GET','POST']) {
+            assert.equal(await status(prefix + '/probe', auth, method), 401);
+        }
+    }
+    assert.equal(hits, 0);
+    assert.equal(await status('/Admin_Api/probe', good), 204);
+    if (main) {
+        assert.equal(await status('/admin_api/forum/probe', good), 204);
+        assert.equal(await status('/admin_api/server/lifecycle', good), 200);
+        assert.equal(await status('/admin_api/missing', good), 404);
+        assert.equal(await status('/ordinary', 'Bearer client'), 204);
+        assert.equal(await status('/ordinary', good), 401);
+        assert.equal(await status('/AdminPanel/login.html', undefined, 'GET', 'text/html'), 302);
+        assert.equal(await status('/admin_api/login.html', undefined), 401);
+    }
+    ctx.ADMIN_PASSWORD = '';
+    assert.equal(await status('/Admin_Api/probe', good), 503);
+});
\ No newline at end of file
```

#### Recent Merged Pull Requests:
- **PR #676** (2026-11-28): fix(ssh): 槽位租约化并发加固 + 探针防重入锁修复 (@awei807-wei)
- **PR #675** (closed): fix(ssh): 槽位租约化并发加固 + 探针防重入锁修复 (@awei807-wei)
- **PR #674** (2026-11-28): fix(plugins): 统一补齐 5 个内置插件的 USE_PUBLIC_URL 斜杠规整化与回退逻辑并完善跨平台单测 (@infinite-vector)
- **PR #669** (2026-11-28): docs: add Turkish README translation (README_tr.md) (@Burakceliks)
- **PR #668** (2026-11-28): docs(TVStxt): 优化 VchatRendering 主题自适应指引，兼容浅色白天模式并避免暗底混用主题文字变量 (@InSciTech)
- **PR #667** (2026-11-28): fix(knowledge-base): 标签一致性修复支持重试并复用向量 (@miaotouy)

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

## X. ssh): 槽位租约化并发加固 + 探针防重入锁修复

**RULE**:
When implementing operations in `Plugin/LinuxShellExecutor/LinuxShellExecutor.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lioensky/VCPToolBox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e606b631`: ssh): 槽位租约化并发加固 + 探针防重入锁修复. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `Plugin/LinuxShellExecutor/LinuxShellExecutor.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
        // 在途探针集合：runId -> 探针令牌(Symbol)。
        // 用 Map 而非 Set 是为了做 owner 校验：旧探针的 finally 不得误删新探针的锁。
        this.inFlightTaskProbes = new Map();
                // 正常长命令到 syncWaitMs 时 wrapper 会主动输出 __VCP_TIMEOUT__ 正常退出，
                // 只有 SSH TCP 通道彻底僵死才会撞上 SSH_COMMAND_TIMEOUT；此时目标机 nohup
                // 进程已脱钩，断开僵死通道既不杀后台任务，又能让后续请求立刻自愈重连。
                disconnectOnCommandTimeout: true,
                signal: options.signal,
    _scheduleTaskProbeLoop(task, options = {}) {
        if (!this.inFlightTaskProbes) this.inFlightTaskProbes = new Set();
        const intervalMs = Number(options.intervalMs) > 0
            ? Number(options.intervalMs)
            : TASK_PROBE_INTERVAL_MS;
            // 防重入：远端阻塞时单次探针可能比间隔更慢，禁止叠加并发探针抢 SSH 槽位
            if (this.inFlightTaskProbes.has(task.runId)) {
                logDebug(`[LinuxShellExecutor] 探针仍在途，跳过本轮: ${task.runId}`);
                return;
            }
            // 令牌用于 owner 校验：只有持有当前令牌的探针才能在 finally 里解锁，
            // 避免被 stop 后重新 schedule 前遗留的旧探针误删新探针的锁。
            const probeToken = Symbol(task.runId);
            this.inFlightTaskProbes.set(task.runId, probeToken);
            this._probeTask(current, { silent: 
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
                disconnectOnCommandTimeout: false,
    _scheduleTaskProbeLoop(task) {
            this._probeTask(current, { silent: true }).catch((error) => {
                logDebug(`[LinuxShellExecutor] 后台任务探针失败 ${task.runId}: ${error.message}`);
            });
        }, TASK_PROBE_INTERVAL_MS);
async function handleQueryTask(executor, args = {}) {
            const probe = await executor._probeTask(task, { tailBytes: 1024 * 1024 });
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e606b631` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
