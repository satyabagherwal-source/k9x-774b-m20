# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: lioensky-vcptoolbox-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lioensky-vcptoolbox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T21:09:20.915Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lioensky-vcptoolbox-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lioensky-vcptoolbox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T21:09:20.915Z`  
> **Learning ID**: `LEARN-EVO-lioensky-vcptoolbox-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lioensky-vcptoolbox-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lioensky-vcptoolbox-learnings.md`  
> **Source**: github ([https://github.com/lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox))  
> **Source Version**: `12d0fd89`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T21:09:09.317Z  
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
> **Harvest Timestamp**: 2026-12-19T21:09:09.310Z  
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
- **Issue #744** (2026-12-19): **fix(plugins): 统一补齐插件 configSchema 配置契约与文档对齐，修复管理面板描述解析及 JEV 跨仓单测**
  *Symptoms*: Closes #692 Closes #695 Closes #696 Closes #697 Closes #698  ## 一、动机与背景  近期仓库积累了若干围绕「插件配置契约与文档一致性」及「跨仓 JEV 生态单测契约漂移」的反馈（#692、#695、#696、#697、#698），经逐项穿透宿主 `Plugin.js`、`AdminPanel-Vue` 与各插件源码后，归纳出三类核心工程痛点：  1. **宿主 `configSchema` 白名单下的漏登断路与模板死键并存（#695、#696、#697、#698）**：    - `Plugin.js` 的 `_getPluginConfig()` 基于安全隔离设计，仅遍历并转型 `manifest.configSchema` 中显式声明的配置项后注入常驻插件 `initialConfig` 或子进程 `envForProcess`。    - 部分插件（如 `OneRing`、`PlaceholderExplorerCommand` 及其孪生静态插件 `PlaceholderExplorer`、`FileListGenerator`、`VSearch`、`FlashDeepSearch`、`FileOperator`、`PaperReader`）在代码或 `config.env.example` 中定义了真实生效的配置键，却漏登记于 `configSchema`，导致根配置继承、管理面板可视化配置乃至常驻预处理器/静态扫描子进程的环境注入静默失效。    - 另有部分插件（`FileOperator`、`VCPLog`、`CapturePreprocessor`、`AgnesVideoGen`、`FlashDeepSearch`）在 `config.env.example`（及历史跟踪的 `FileOperator/config.env`）中残留了代码从未读取的死键（如虚假的自动备份开关 `CREATE_BACKUPS`、未实现的 Gotify 推送与截图分析模式、已迁入 VCPSafe 信任库的明文 `VCP_Key`），或存在多处默认值矛盾（`FileOperator` 的 `MAX_FILE_SIZE` 在模板、README 与代码中分别为 `20485760`、`10485760`、`20971520`）及跨平台不可移植路径（`AICodeWorker` 的 `AGY_BIN` 硬编码 Linux 家目录）。 2. **`AdminPanel-Vue` 对对象式 `configSchema.description` 的展示盲区**：    - 仓库内已有 80 余个插件采用 `{ "type": "...", "description": "...", "default": ... }` 的对象式 `configSchema` 结构，但 `AdminPanel-Vue/src/stores/pluginConfig.ts` 的 `getSchemaDescription(key)` 仅读取旧版顶层 `configSchemaDescriptions?.[key]`，导致绝大多数插件在配置页退化显示为 `Schema 定义: <KEY>`，无法呈现配置优先级与边界说明。 3. **双仓联调环境下的 JEV 生态单测契约过期（#692）**：    - `VCPChat` 侧 `TopicSponsor` 自 v2.2.0 起已移除 `ListUnlockedTopics` 等历

- **Issue #743** (2026-12-19): **fix(ImageProcessor): 合并同图并发转写，兼容上游返回的 SSE**
  *Symptoms*: ## 问题  同一张图在首轮转写结束前，又随工具续轮或上下文预览到达时，几次请求都会查到 SQLite 缓存为空，各自调用多模态模型。部分网关还会返回 `data:` 开头的 SSE，原来的 `response.json()` 会把成功回包当成解析失败再试。实际排查中，同一张图出现过 3 组重叠转写，每组各尝试 3 次。  ## 修改  - 在同一插件进程内按现有媒体缓存键共享进行中的转写及重试。各调用方独立生成媒体编号与聊天／召回格式，最后一个等待者取消时才中止上游请求。 - 普通转写和手动重新识别都显式请求 `stream: false`。若网关仍返回 SSE，按正文解析并拼接首个候选的内容，兼容响应头误标为 JSON 的情况。 - 流缺少结束标记且没有 `finish_reason` 时按失败处理，避免把半截描述写入缓存。沿用现有 SQLite 表和缓存键。 - 普通转写和手动重识别每次尝试最多等待 60 秒，超时后按原重试策略处理。识别 JSON 和 SSE 错误、异常结束原因及数组文本块，保留空末帧之前的增量正文。  ## 验证  使用本地 HTTP 模拟上游和独立 SQLite 数据库。三个独立请求同时引用同一张图片只发出一次上游请求；首个调用取消后，其余调用仍能拿到结果；流中断后同图可重试并正常缓存。  ```sh node --test --test-force-exit tests/imageProcessorUpstream.test.js tests/vcpContextBridge.test.js ```  15 项通过。 
  **Post-Mortem & Fix Analysis**:
  > 唯一一处行为取舍备忘（非 Bug，知悉即可） 'length' 与 'max_tokens' 也放进了 ABNORMAL_FINISH： 在默认 MultiModalModelOutputMaxTokens = 50000 下这很合理（比如推理型视觉模型思考耗尽预算导致正文被腰斩时，拒绝把半截描述写进永久 SQLite 缓存，完全契合本 PR“防半截入库”的目标）； 唯一边界是如果管理员在面板里特意把 MultiModalModelOutputMaxTokens 调得很小（比如 200~300）想靠硬截断省 token，撞上限会被当作异常结束重试后报错。只要保持正常的输出上限配置就不会触发。 总之并无问题，merge了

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

### Incident Patch 1: `12d0fd89` (2026-12-19)
**Commit Message**: fix: Loop Compaction 请求入口阻塞等待期间提前建立 SSE 并持续保活 (#742)

* fix: keep streaming clients alive during blocking request-start loop compaction

* fix(vcpLoop): 收敛入口压缩早建流的中止守卫、活性续期与 JSON 回退协议细节

提前声明 touchRequestActivity 并在保活脉冲中刷新活跃时间戳；将 throwIfRequestAborted 提至 atRequestStart 之后无条件执行以避免中止时误触出站预算错误；补齐首包连接失败与非流式回退期间的保活交接、vcp_checkpoint 通知下发及并行 tool_calls.index 规范化；抽离 createCompactionKeepAlive 并补充 Handler 集成分支单测。

---------

Co-authored-by: infinite-vector <[REDACTED_EMAIL]>

**File**: `modules/chatCompletionHandler.js` (modified, +113/-28)
```diff
@@ -64,6 +64,58 @@ function normalizeClientIp(ip) {
   return ip || 'unknown';
 }
 
+function createCompactionKeepAlive({
+  res,
+  signal,
+  stream,
+  isAborted = () => Boolean(signal?.aborted),
+  onPulse = null,
+  intervalMs = 10000,
+  setIntervalFn = setInterval,
+  clearIntervalFn = clearInterval,
+}) {
+  let compactionTimer = null;
+  const stop = () => {
+    if (compactionTimer !== null) {
+      clearIntervalFn(compactionTimer);
+      compactionTimer = null;
+    }
+    signal?.removeEventListener?.('abort', stop);
+    res?.off?.('close', stop);
+    res?.off?.('finish', stop);
+  };
+  const start = () => {
+    if (!stream || compactionTimer !== null || res.headersSent ||
+        res.writableEnded || res.destroyed || isAborted()) return;
+    res.status(200);
+    res.setHeader('Content-Type', 'text/event-stream');
+    res.setHeader('Cache-Control', 'no-cache, no-transform');
+    res.setHeader('X-Accel-Buffering', 'no');
+    res.flushHeaders?.();
+    const pulse = () => {
+      if (res.writableEnded || res.destroyed || isAborted()) {
+        stop();
+        return;
+      }
+      onPulse?.();
+      if (res.writableNeedDrain) return;
+      try {
+        res.write(': vcp-compaction-keepalive\n\n');
+        res.flush?.();
+      } catch (_) {
+        stop();
+      }
+    };
+    compactionTimer = setIntervalFn(pulse, intervalMs);
+    compactionTimer.unref?.();
+    signal?.addEventListener?.('abort', stop, { once: true });
+    res.once?.('close', stop);
+    res.once?.('finish', stop);
+    pulse();
+  };
+  return { start, stop };
+}
+
 class ResponseReplayCache {
   constructor({ enabled = false, maxEntries = 100, debugMode = false } = {}) {
     this.enabled = enabled;
@@ -895,6 +947,25 @@ class ChatCompletionHandler {
 
     let clientDisconnectedAbortReason = null;
     let cleanupClientDisconnectListeners = () => {};
+    let lastActivityTouchMs = 0;
+    const touchRequestActivity = () => {
+      if (!id) return;
+      const now = Date.now();
+      if (now - lastActivityTouchMs < 1000) return;
+      lastActivityTouchMs = now;
+      const reqEntry = activeRequests?.get?.(id);
+      if (reqEntry) reqEntry.lastActivityAt = now;
+    };
+    // Blocking request-start compaction can outlast the client's HTTP headers timeout.
+    // Keep the downstream stream alive until the normal response handler takes over.
+    const { start: startCompactionKeepAlive, stop: stopCompactionKeepAlive } = createCompactionKeepAlive({
+      res,
+      signal: abortController.signal,
+      stream: isOriginalRequestStreaming,
+      isAborted: () => Boolean(abortController.signal.aborted || activeRequests?.get?.(id)?.aborted),
+      onPulse: touchRequestActivity,
+    });
+    let responseHandlerStarted = false;
     let finalizeResponseCacheRecorder = () => {};
     let interactionCompletion = null;
     let interactionOutcomeAccepted = false;
@@ -1396,11 +1467,13 @@ class ChatCompletionHandler {
       originalBody = nativeTools.body;
       let finalUpstreamBody = projectToolBatchForUpstream({ ...originalBody, stream: willStreamResponse });
       // 断点压缩：新的一句也是断点。过压缩线就和首轮一起发存档；过等待线先等存档拼好再发，消息改了就重建首轮请求。
-      if (await loopCompaction?.atRequestStart({
+      const compactedAtStart = await loopCompaction?.atRequestStart({
         body: finalUpstreamBody, messages: originalBody.messages,
+        onWait: startCompactionKeepAlive,
         upstream: { apiUrl, apiKey, signal: abortController.signal },
-      })) {
-        throwIfRequestAborted();
+      });
+      throwIfRequestAborted();
+      if (compactedAtStart) {
         finalUpstreamBody = projectToolBatchForUpstream({ ...originalBody, stream: willStreamResponse });
       }
 
@@ -1469,16 +1542,19 @@ class ChatCompletionHandler {
       const isUpstreamStreaming =
         willStreamResponse && firstAiAPIResponse.headers.get('content-type')?.includes('text/event-stream');
 
-      if (!res.headersSent) {
+      throwIfRequestAborted();
+      if (!res.headersSent || (isOriginalRequestStreaming && firstAiAPIResponse.status !== 200)) {
         const upstreamStatus = firstAiAPIResponse.status;
 
         if (isOriginalRequestStreaming && upstreamStatus !== 200) {
           // If streaming was requested, but upstream returned a non-200 status (e.g., 400, 401, 502, 504),
           // we must return 200 OK and stream the error as an SSE chunk to prevent client listener termination.
-          res.status(200);
-          res.setHeader('Content-Type', 'text/event-stream');
-          res.setHeader('Cache-Control', 'no-cache');
-          res.setHeader('Connection', 'keep-alive');
+          if (!res.headersSent) {
+            res.status(200);
+            res.setHeader('Content-Type', 'text/event-stream');
+            res.setHeader('Cache-Control', 'no-cache');
+            res.setHeader('Connection', 'keep-ali
```

**File**: `modules/handlers/nonStreamHandler.js` (modified, +37/-1)
```diff
@@ -940,7 +940,43 @@ class NonStreamHandler {
     if (writeChatLog) writeChatLog(originalBody, chatLogs);
     // OneRing 由主流程在整轮完成且响应发送完成后提交。
     if (!res.writableEnded && !res.destroyed) {
-      res.send(Buffer.from(JSON.stringify(finalJsonResponse)));
+      // A blocking checkpoint may have already opened SSE before an upstream JSON fallback.
+      if (res.headersSent && String(res.getHeader?.('Content-Type')).includes('text/event-stream')) {
+        try {
+          this.context.loopCompaction?.sendNoticeOnce?.(vcp_checkpoint => {
+            res.write(`data: ${JSON.stringify({
+              object: 'chat.completion.chunk',
+              model: originalBody.model,
+              choices: [{ index: 0, delta: {}, finish_reason: null }],
+              vcp_checkpoint,
+            })}\n\n`);
+          });
+        } catch { /* 通知失败不影响正文，接续时可重试 */ }
+        const toStreamDelta = message => {
+          if (!message || typeof message !== 'object') return undefined;
+          if (!Array.isArray(message.tool_calls)) return message;
+          return {
+            ...message,
+            tool_calls: message.tool_calls.map((toolCall, toolIndex) => (
+              toolCall && typeof toolCall === 'object'
+                ? { ...toolCall, index: toolCall.index ?? toolIndex }
+                : toolCall
+            )),
+          };
+        };
+        const chunk = {
+          ...finalJsonResponse,
+          object: 'chat.completion.chunk',
+          choices: (finalJsonResponse.choices ?? []).map(({ message, ...choice }, index) => ({
+            ...choice,
+            index: choice.index ?? index,
+            delta: toStreamDelta(message) ?? choice.delta ?? {},
+          })),
+        };
+        res.end(`data: ${JSON.stringify(chunk)}\n\ndata: [DONE]\n\n`);
+      } else {
+        res.send(Buffer.from(JSON.stringify(finalJsonResponse)));
+      }
     }
     return {
       completed: completed && !abortController?.signal.aborted && !res.destroyed,
```

**File**: `modules/vcpLoop/breakpointCompaction.js` (modified, +3/-1)
```diff
@@ -879,7 +879,7 @@ function createLoopCompaction({ env = process.env, model = null, requestId, chat
         },
         // 新的一句也是断点：发首轮之前按用量判断。过压缩线就和首轮一起发存档（同一份请求加一句指令，命中缓存）；
         // 过等待线就先等存档回来、拼好再发。有现成的存档直接拼，不用等。返回 true 表示 messages 改了，调用方要重建首轮请求。
-        async atRequestStart({ body, messages, upstream: target = null }) {
+        async atRequestStart({ body, messages, upstream: target = null, onWait }) {
             if (!splices || !Array.isArray(messages) || !body) return false;
             if (target) upstream = target;
             const heads = leadingSystems(messages).map(fingerprint);
@@ -889,6 +889,7 @@ function createLoopCompaction({ env = process.env, model = null, requestId, chat
             let changed = false;
             if (pending && used >= W) {
                 const startedAt = now();
+                onWait?.();
                 await untilStopped(pending);
                 emit('wait', { k: 0, used, H, W, waitedMs: now() - startedAt, ready: ready !== null });
             }
@@ -910,6 +911,7 @@ function createLoopCompaction({ env = process.env, model = null, requestId, chat
             launch(0, messages.length, { body, loopCount: messages.length }, messages.length, anchorAt(0, messages, messages.length));
             if (used >= W) {
                 const startedAt = now();
+                onWait?.();
                 await untilStopped(pending);
                 emit('wait', { k: 0, used, H, W, waitedMs: now() - startedAt, ready: ready !== null });
                 if (ready && applySplice(messages, 0, used)) changed = true;
```

**File**: `tests/breakpointCompactionCarry.test.js` (modified, +27/-1)
```diff
@@ -309,7 +309,9 @@ test('接过来的存档失败了：这一句马上自己重发，不停在“
     gate.resolve();
     // 用量过等待线：先等接过来的那份（失败），再自己发一份、等它回来拼上
     const big = { model: 'm', messages: [{ role: 'user', content: '字'.repeat(60000) }] };
-    assert.equal(await loop.atRequestStart({ body: big, messages }), true);
+    let waits = 0;
+    assert.equal(await loop.atRequestStart({ body: big, messages, onWait: () => { waits++; } }), true);
+    assert.equal(waits, 2); // First wait for the carried job, then for its replacement.
     assert.equal(n, 3);
     const starts = t.rows.filter(row => row.type === 'breakpoint' && row.kind === 'request_in');
     assert.equal(starts.at(-1).decision, 'would_start');
@@ -425,3 +427,27 @@ test('契约点之后又有几条长回复（上百个批次）：照样找到
     assert.equal(t.rows.find(row => row.type === 'carry').anchor, 'A1');
     assert.deepEqual(messages.slice(-3), later.slice(-3));
 });
+
+test('request-start wait notification precedes checkpoint completion and is absent below the threshold', { timeout: 5000 }, async () => {
+    const gate = deferred();
+    const t = setup({ fetch: () => gate.promise.then(() => archiveStream()) });
+    const loop = t.make();
+    const messages = [SYSTEM, { role: 'user', content: 'previous' },
+        { role: 'assistant', content: '字'.repeat(60000) }, { role: 'user', content: 'next' }];
+    loop.noteRequestIn(messages);
+    let waits = 0;
+    const pending = loop.atRequestStart({ body: { model: 'm', messages }, messages,
+        onWait: () => { waits++; } });
+    assert.equal(waits, 1);
+    assert.equal(t.rows.some(row => row.type === 'checkpoint'), false);
+    gate.resolve();
+    await pending;
+    assert.equal(waits, 1);
+    assert.equal(t.rows.findLast(row => row.type === 'wait').ready, true);
+
+    const small = [SYSTEM, { role: 'user', content: 'short' }];
+    const next = t.make();
+    next.noteRequestIn(small);
+    assert.equal(await next.atRequestStart({ body: { model: 'm', messages: small }, messages: small,
+        onWait: () => assert.fail('short requests must not open SSE early') }), false);
+});
```

**File**: `tests/breakpointCompactionKeepAlive.test.js` (added, +444/-0)
```diff
@@ -0,0 +1,444 @@
+'use strict';
+
+const test = require('node:test');
+const assert = require('node:assert/strict');
+const { EventEmitter, getEventListeners } = require('node:events');
+const fs = require('node:fs');
+const http = require('node:http');
+const os = require('node:os');
+const path = require('node:path');
+const ChatCompletionHandler = require('../modules/chatCompletionHandler');
+const { CHECKPOINT_PROMPT } = require('../modules/vcpLoop/breakpointCompactionPrompt');
+
+const { createCompactionKeepAlive } = ChatCompletionHandler;
+const CHECKPOINT = '<context_checkpoint>\n### 1. 目标\n- 继续处理请求\n</context_checkpoint>';
+
+function deferred() {
+    let resolve;
+    const promise = new Promise(r => { resolve = r; });
+    return { promise, resolve };
+}
+
+function setup(stream = true) {
+    const res = new EventEmitter();
+    const controller = new AbortController();
+    const headers = new Map();
+    const writes = [];
+    const timers = new Set();
+    let pulses = 0;
+    let externallyAborted = false;
+    res.status = code => { res.statusCode = code; return res; };
+    res.setHeader = (key, value) => {
+        assert.ok(!res.headersSent);
+        headers.set(key.toLowerCase(), value);
+    };
+    res.flushHeaders = () => { res.headersSent = true; };
+    res.write = value => { writes.push(value); return true; };
+    const keepAlive = createCompactionKeepAlive({
+        res,
+        signal: controller.signal,
+        stream,
+        isAborted: () => Boolean(controller.signal.aborted || externallyAborted),
+        onPulse: () => { pulses++; },
+        setIntervalFn(fn, ms) {
+            assert.equal(ms, 10000);
+            const timer = { fn, unref() {} };
+            timers.add(timer);
+            return timer;
+        },
+        clearIntervalFn(timer) { timers.delete(timer); },
+    });
+    return {
+        res, headers, controller, writes, timers,
+        get pulses() { return pulses; },
+        markExternallyAborted() { externallyAborted = true; },
+        begin: keepAlive.start,
+        stop: keepAlive.stop,
+        tick: () => { for (const timer of timers) timer.fn(); },
+    };
+}
+
+function createMockSseResponse() {
+    const res = new EventEmitter();
+    const headers = new Map();
+    const chunks = [];
+    res.headersSent = false;
+    res.writableEnded = false;
+    res.destroyed = false;
+    res.statusCode = 200;
+    res.status = code => { res.statusCode = code; return res; };
+    res.setHeader = (key, value) => {
+        assert.ok(!res.headersSent, `setHeader(${key}) called after headersSent`);
+        headers.set(String(key).toLowerCase(), value);
+    };
+    res.getHeader = key => headers.get(String(key).toLowerCase());
+    res.getHeaders = () => Object.fromEntries(headers);
+    res.flushHeaders = () => { res.headersSent = true; };
+    res.write = (chunk, encoding, callback) => {
+        res.headersSent = true;
+        chunks.push(Buffer.isBuffer(chunk) ? chunk.toString('utf8') : String(chunk));
+        const cb = typeof encoding === 'function' ? encoding : callback;
+        cb?.();
+        return true;
+    };
+    res.end = (chunk, encoding, callback) => {
+        if (chunk !== undefined && chunk !== null) {
+            chunks.push(Buffer.isBuffer(chunk) ? chunk.toString('utf8') : String(chunk));
+        }
+        res.headersSent = true;
+        res.writableEnded = true;
+        const cb = typeof encoding === 'function' ? encoding : callback;
+        cb?.();
+        res.emit('finish');
+    };
+    res.send = payload => {
+        res.end(payload);
+        return res;
+    };
+    res.json = payload => {
+        res.setHeader('Content-Type', 'application/json');
+        res.end(JSON.stringify(payload));
+        return res;
+    };
+    return { res, headers, chunks };
+}
+
+async function setupHandlerHarness(t, onMainRequest) {
+    const dir = fs.mkdtempSync(path.join(os.tmpdir(), 'vcp-keepalive-handler-'));
+    const prevDir = process.env.LoopCompactionDir;
+    const prevGuard = process.env.ContextBudgetGuard;
+    process.env.LoopCompactionDir = dir;
+    process.env.ContextBudgetGuard = 'enforce';
+
+    const checkpointGate = deferred();
+    const checkpointArrived = deferred();
+    let checkpointRequests = 0;
+    let mainRequests = 0;
+
+    const server = http.createServer(async (req, res) => {
+        let raw = '';
+        for await (const chunk of req) raw += chunk;
+        const body = JSON.parse(raw);
+        const lastContent = body.messages?.at(-1)?.content;
+        if (lastContent === CHECKPOINT_PROMPT) {
+            checkpointRequests++;
+            checkpointArrived.resolve();
+            await checkpointGate.promise;
+            res.writeHead(200, { 'Content-Type': 'text/event-stream' });
+            res.write(`data: ${JSON.stringify({ choices: [{ index: 0, delta: { content: CHECKPOINT }, finish_reason: null }] })}\n\n`);
+            res.end(`data: ${JSON.stringify({ choices: [{ ind
```

---

### Incident Patch 2: `881d956b` (2026-12-19)
**Commit Message**: fix(plugins): 统一补齐插件 configSchema 配置契约与文档对齐，修复管理面板描述解析及 JEV 跨仓单测 (#692 #695 #696 #697 #698) (#744)

**File**: `AdminPanel-Vue/src/stores/pluginConfig.ts` (modified, +9/-1)
```diff
@@ -181,7 +181,15 @@ export const usePluginConfigStore = defineStore('plugin-config', () => {
   }
 
   function getSchemaDescription(key: string): string {
-    return pluginData.value?.manifest.configSchemaDescriptions?.[key] || `Schema 定义: ${key}`
+    const explicitDesc = pluginData.value?.manifest.configSchemaDescriptions?.[key]
+    if (explicitDesc) {
+      return explicitDesc
+    }
+    const schemaEntry = pluginData.value?.manifest.configSchema?.[key]
+    if (schemaEntry && typeof schemaEntry === 'object' && typeof schemaEntry.description === 'string' && schemaEntry.description.trim()) {
+      return schemaEntry.description.trim()
+    }
+    return `Schema 定义: ${key}`
   }
 
   async function removeCustomField(key: string) {
```

**File**: `AdminPanel-Vue/src/types/api.plugin.ts` (modified, +8/-1)
```diff
@@ -53,14 +53,21 @@ export interface PluginJevDeclaration {
   }>;
 }
 
+export interface PluginConfigSchemaEntry {
+  type?: string;
+  description?: string;
+  default?: string | number | boolean;
+  group?: string;
+}
+
 export interface PluginManifest {
   jev?: PluginJevDeclaration;
   name: string;
   pluginType?: string;
   displayName?: string;
   description?: string;
   version?: string;
-  configSchema?: Record<string, string>;
+  configSchema?: Record<string, string | PluginConfigSchemaEntry>;
   configSchemaDescriptions?: Record<string, string>;
   defaults?: Record<string, string>;
   icon?: string;
```

**File**: `AdminPanel-Vue/tests/stores/pluginConfig.test.ts` (modified, +56/-0)
```diff
@@ -236,4 +236,60 @@ describe("plugin config store", () => {
     expect(saveCall[1]).not.toContain("HTTP_PROXY=");
     expect(saveCall[1]).not.toContain("DebugMode=");
   });
+
+  it("resolves schema descriptions from configSchemaDescriptions and object-form configSchema without persisting unset object defaults", async () => {
+    const store = usePluginConfigStore();
+
+    mockGetPlugins.mockResolvedValue([
+      {
+        manifest: {
+          name: "VSearch",
+          configSchema: {
+            VSearchKey: {
+              type: "string",
+              description: "用于访问大模型服务的API Key。",
+            },
+            SearchMode: {
+              type: "string",
+              description: "默认搜索模式说明",
+            },
+            USE_PUBLIC_URL: {
+              type: "boolean",
+              description: "公网链接开关",
+              default: false,
+            },
+            EMPTY_DESC: {
+              type: "string",
+              description: "   ",
+            },
+          },
+          configSchemaDescriptions: {
+            VSearchKey: "顶层覆盖描述优先",
+          },
+        },
+        enabled: true,
+        configEnvContent: "VSearchKey=sk-demo",
+      },
+    ]);
+    mockSavePluginConfig.mockResolvedValueOnce(undefined);
+    mockParseEnvToList.mockReturnValue([
+      {
+        key: "VSearchKey",
+        value: "sk-demo",
+        isCommentOrEmpty: false,
+        isMultilineQuoted: false,
+      },
+    ]);
+
+    await store.loadPluginConfig("VSearch");
+
+    expect(store.getSchemaDescription("VSearchKey")).toBe("顶层覆盖描述优先");
+    expect(store.getSchemaDescription("SearchMode")).toBe("默认搜索模式说明");
+    expect(store.getSchemaDescription("EMPTY_DESC")).toBe("Schema 定义: EMPTY_DESC");
+
+    await store.savePluginConfig("VSearch");
+    const saveCall = mockSavePluginConfig.mock.calls[0] as [string, string];
+    expect(saveCall[1]).toContain("VSearchKey=sk-demo");
+    expect(saveCall[1]).not.toContain("USE_PUBLIC_URL=");
+  });
 });
```

**File**: `Plugin/AICodeWorker/config.env.example` (modified, +5/-4)
```diff
@@ -85,10 +85,11 @@ REDACT_SECRETS=true
 # 关闭(false)时：插件行为与从前完全一致，只用 opencode。
 ENABLE_ANTIGRAVITY=false
 
-# agy 可执行文件路径。
-# ⚠️ 强烈建议填【绝对路径】：VCP(pm2)进程 PATH 通常不含 ~/.local/bin，只填 agy 会找不到。
-#    用 `which agy` 查实际路径（一般是 /home/<用户名>/.local/bin/agy）。
-AGY_BIN=/home/youruser/.local/bin/agy
+# agy 可执行文件路径（留空时默认从系统 PATH 查找 `agy`）。
+# ⚠️ 若使用 PM2 或守护进程启动 VCP 导致 PATH 不含用户级安装目录，建议填绝对路径：
+#    - Linux/macOS：用 `which agy` 查询（通常为 /home/<用户名>/.local/bin/agy）
+#    - Windows：用 `where agy` 查询（通常为 C:/Users/<用户名>/AppData/Local/agy/bin/agy.exe）
+AGY_BIN=
 
 # agy 模型。留空 = 用 agy 登录时的默认模型（通常 Gemini 3.5 Flash (High)）。
 # 调用插件时也可传 model 参数按任务难度临时覆盖（最难的活用最强模型）。
```

**File**: `Plugin/AgnesVideoGen/config.env.example` (modified, +0/-3)
```diff
@@ -18,9 +18,6 @@ AGNES_VIDEO_DEFAULT_NUM_FRAMES=121
 # 默认帧率（每秒多少帧，1-60）。帧率越高越流畅，但同样帧数下时长更短。
 AGNES_VIDEO_DEFAULT_FRAME_RATE=24
 
-# 最长等待时间（秒）。视频生成慢，默认等 8 分钟，超了就报超时。
-AGNES_VIDEO_MAX_WAIT_SECONDS=480
-
 # 注：图片/视频链接用"对外地址"还是"内部地址"的开关(USE_PUBLIC_URL)，
 # 已统一放在主 config.env 里，这里不用再写，改一处全局生效。
 
```

**File**: `Plugin/CapturePreprocessor/config.env.example` (modified, +4/-12)
```diff
@@ -1,13 +1,5 @@
-# 此配置文件专门用于控制占位符 {{VCPScreenShot}} 和 {{VCPCameraCapture}} 的行为。
-# 它不会影响通过标准工具调用 (Tool Call) 时的插件行为。
+# CapturePreprocessor 插件配置示例
+# 本插件作为分布式 ScreenPilot 屏幕与窗口捕获前置门面，捕获到的截图或窗口状态将直接注入当前上下文。
 
-# 可选值:
-# full_analysis: 预先通过多模态模型分析图片，然后将图片和分析结果一起发送给AI。
-# direct_to_ai:  直接将图片发送给AI，让AI自行分析。
-# capture_only:  仅捕获图片并保存（如果设置了路径），不发送给任何AI，以保护隐私。
-
-# 控制 {{VCPScreenShot}} 占位符的行为
-PLACEHOLDER_SCREENSHOT_MODE=direct_to_ai
-
-# 控制 {{VCPCameraCapture}} 占位符的行为
-PLACEHOLDER_CAMERA_MODE=direct_to_ai
+# 调用分布式 ScreenPilot 的最大等待超时时间（毫秒，正整数，默认 30000）
+MONITOR_TIMEOUT_MS=30000
```

**File**: `Plugin/FileListGenerator/plugin-manifest.json.block` (modified, +10/-0)
```diff
@@ -16,6 +16,16 @@
   },
   "refreshIntervalCron": "*/5 * * * *",
   "configSchema": {
+    "FILE_EXTENSION_WHITELIST": {
+      "type": "string",
+      "description": "允许纳入列表的文件扩展名白名单（逗号分隔、不含点号，如 txt,md,pdf,docx；留空表示允许全部非隐藏文件）",
+      "default": ""
+    },
+    "MAX_FILES_PER_DIRECTORY": {
+      "type": "string",
+      "description": "每个目录按最近修改时间保留的最大文件条数（正整数字符串；留空表示不限制）",
+      "default": ""
+    },
     "USE_PUBLIC_URL": {
       "type": "string",
       "description": "（可选）是否使用公网地址返回图片/文件 URL：true=使用 VarHttpsUrl（不带端口，适用于反代），false=使用 VarHttpUrl:端口（局域网），默认 false",
```

**File**: `Plugin/FileOperator/README.md` (modified, +5/-2)
```diff
@@ -28,9 +28,12 @@ FileOperator（内部名称ServerFileOperator）是 VCP 的核心文件系统插
 | `ALLOWED_DIRECTORIES` | 允许操作的目录白名单（逗号分隔的绝对路径），为空则允许所有目录 | 空 |
 | `DEFAULT_DOWNLOAD_DIR` | DownloadFile 的默认下载路径 | - |
 | `WEB_FILE_DIR` | WebReadFile/DownloadFile 的默认文件存储目录，优先级高于 DEFAULT_DOWNLOAD_DIR | VCPToolBox/file/ |
-| `MAX_FILE_SIZE` | 允许操作的最大文件大小（字节） | 10485760 (10MB) |
+| `BASE_PATH` | 解析裸相对路径（如 `Plugin/foo/bar`）的基准目录 | VCPToolBox 根目录 |
+| `MAX_FILE_SIZE` | 允许操作的最大文件大小（字节） | 20971520 (20MB) |
 | `MAX_DIRECTORY_ITEMS` | ListDirectory 返回的最大条目数 | 1000 |
 | `MAX_SEARCH_RESULTS` | SearchFiles 返回的最大结果数 | 100 |
+| `ENABLE_RECURSIVE_OPERATIONS` | 是否允许递归目录操作 | true |
+| `ENABLE_HIDDEN_FILES` | 列表与搜索是否包含隐藏文件 | false |
 | `DEBUG_MODE` | 是否启用调试日志 | false |
 
 ## 命令一览
@@ -233,7 +236,7 @@ content:「始exp」{
 2. **EditFile 要求文件存在**：如果文件不存在会报错，请先用 WriteFile 创建
 3. **RenameFile 防覆盖**：如果目标文件名已存在会报错，不会静默覆盖
 4. **路径安全**：如果配置了 ALLOWED_DIRECTORIES，所有操作都会验证路径是否在白名单内
-5. **大文件限制**：默认最大 10MB，可通过 MAX_FILE_SIZE 调整
+5. **大文件限制**：默认最大 20MB（20971520 字节），可通过 MAX_FILE_SIZE 调整
 6. **文档解析**：ReadFile 自动识别 PDF/Word/Excel/CSV 并提取文本，无需额外配置
 
 ## 文件结构
```

---

### Incident Patch 3: `8a534d2d` (2026-12-19)
**Commit Message**: fix(ImageProcessor): 合并同图并发转写，兼容上游返回的 SSE (#743)

* fix(ImageProcessor): 合并同图并发转写并兼容上游 SSE 回包

按媒体缓存键共享进行中的转写与重试，分别处理调用方的取消、编号和召回格式。显式请求非流式输出，兼容网关返回的 SSE，流提前结束时保留重试机会。

* fix(ImageProcessor): 拦截异常结束帧并为每次转写设置独立超时

普通转写和手动重识别共用 60 秒请求时限，外部取消可中止重试等待。兼容数组文本块和空末帧，识别 HTTP 200 错误与 SSE 错误事件。改用三个独立请求覆盖同图合并，增加挂起重试和响应完整性测试。

**File**: `Plugin/ImageProcessor/image-processor.js` (modified, +60/-33)
```diff
@@ -1,5 +1,6 @@
 // Plugin/ImageProcessor/image-processor.js
-const fs = require('fs').promises;
+const { setTimeout: delay } = require('node:timers/promises');
+const { requestDescription } = require('./readDescription');
 const path = require('path');
 const crypto = require('crypto');
 const Database = require('better-sqlite3');
@@ -13,6 +14,7 @@ try {
     console.warn('[MultiModalProcessor] multiModalConfigStore unavailable, will fall back to env config:', storeError.message);
 }
 
+const inFlight = new Map();
 let db = null;
 let pluginConfig = {};
 let fetchInstance = null; // Cache fetch instance
@@ -104,17 +106,42 @@ function normalizeUrl(url) {
     return url.replace(/^(https?:\/\/)localhost([:/].*|$)/i, '$1127.0.0.1$2');
 }
 
+// 同一媒体只运行一组上游请求和重试。各调用方单独取消，最后一位退出时才中断上游。
+async function shareTranslation(hash, signal, start) {
+    signal?.throwIfAborted();
+    let job = inFlight.get(hash);
+    if (!job) {
+        job = { controller: new AbortController(), waiters: 0 };
+        job.promise = start(job.controller.signal).finally(() => {
+            if (inFlight.get(hash) === job) inFlight.delete(hash);
+        });
+        inFlight.set(hash, job);
+    }
+
+    job.waiters++;
+    let onAbort;
+    try {
+        if (!signal) return await job.promise;
+        const cancelled = new Promise((_, reject) => {
+            onAbort = () => reject(signal.reason);
+            signal.addEventListener('abort', onAbort, { once: true });
+        });
+        return await Promise.race([job.promise, cancelled]);
+    } finally {
+        if (onAbort) signal.removeEventListener('abort', onAbort);
+        if (--job.waiters === 0 && inFlight.get(hash) === job) {
+            inFlight.delete(hash);
+            job.controller.abort();
+        }
+    }
+}
+
 async function translateMediaAndCacheInternal(base64DataWithPrefix, mediaIndexForLabel, currentConfig) {
     const { signal, forRecall } = currentConfig;
     const formatDescription = description => forRecall
         ? `媒体 ${mediaIndexForLabel + 1}：${description}`
         : `[MULTIMODAL_DATA_${mediaIndexForLabel + 1}_Info: ${description}]`;
     signal?.throwIfAborted();
-    const fetch = await getFetch();
-    const base64PrefixPattern = /^data:(image|audio|video)\/[^;]+;base64,/;
-    const pureBase64Data = base64DataWithPrefix.replace(base64PrefixPattern, '');
-    const mediaMimeType = (base64DataWithPrefix.match(base64PrefixPattern) || ['data:application/octet-stream;base64,'])[0].replace('base64,', '');
-
     const hash = calculateHash(base64DataWithPrefix);
     
     // Check SQLite cache
@@ -128,14 +155,25 @@ async function translateMediaAndCacheInternal(base64DataWithPrefix, mediaIndexFo
         console.error('[MultiModalProcessor] DB Query error:', dbError);
     }
 
+    const result = await shareTranslation(hash, signal, sharedSignal =>
+        translateAndCache(base64DataWithPrefix, hash, mediaIndexForLabel, currentConfig, sharedSignal));
+    if (result.error && forRecall) return null;
+    return formatDescription(result.description ?? result.error);
+}
+
+async function translateAndCache(base64DataWithPrefix, hash, mediaIndexForLabel, currentConfig, signal) {
     console.log(`[MultiModalProcessor] Translating media ${mediaIndexForLabel + 1} (hash: ${hash})...`);
     const { apiUrl, apiKey } = trust.upstream();
     if (!currentConfig.MultiModalModel || !currentConfig.MultiModalPrompt || !apiKey || !apiUrl) {
         console.error('[MultiModalProcessor] Multimodal translation config incomplete.');
-        if (forRecall) return null;
-        return `[MULTIMODAL_DATA_${mediaIndexForLabel + 1}_Info: 多模态数据转译服务配置不完整]`;
+        return { error: '多模态数据转译服务配置不完整' };
     }
 
+    const fetch = await getFetch();
+    const base64PrefixPattern = /^data:(image|audio|video)\/[^;]+;base64,/;
+    const pureBase64Data = base64DataWithPrefix.replace(base64PrefixPattern, '');
+    const mediaMimeType = (base64DataWithPrefix.match(base64PrefixPattern) || ['data:application/octet-stream;base64,'])[0].replace('base64,', '');
+
     const endpoint = `${normalizeUrl(apiUrl).replace(/\/+$/, '')}/v1/chat/completions`;
     const maxRetries = 3;
     let attempt = 0;
@@ -147,6 +185,7 @@ async function translateMediaAndCacheInternal(base64DataWithPrefix, mediaIndexFo
         try {
             const payload = {
                 model: currentConfig.MultiModalModel,
+                stream: false,
                 messages: [{
                     role: "user",
                     content: [
@@ -160,26 +199,19 @@ async function translateMediaAndCacheInternal(base64DataWithPrefix, mediaIndexFo
                 payload.extra_body = { thinking_config: { thinking_budget: currentConfig.MultiModalModelThinkingBudget } };
             }
 
-            const fetchResponse = await fetch(endpoint, {
+            const description = await requestDescription(fetc
```

**File**: `Plugin/ImageProcessor/readDescription.js` (added, +82/-0)
```diff
@@ -0,0 +1,82 @@
+'use strict';
+
+const ABNORMAL_FINISH = new Set([
+    'error', 'failed', 'timeout', 'network_error', 'content_filter', 'abort', 'aborted', 'cancelled', 'canceled',
+    'malformed_response', 'length', 'max_tokens', 'tool_calls', 'function_call'
+]);
+
+function extractText(content) {
+    if (typeof content === 'string') return content;
+    if (!Array.isArray(content)) return '';
+    return content.map(part => {
+        if (typeof part === 'string') return part;
+        if (part?.type && part.type !== 'text' && part.type !== 'output_text') return '';
+        return typeof part?.text === 'string' ? part.text : '';
+    }).join('');
+}
+
+// 错误会进入聊天上下文，只返回可识别的错误类别，避免回显网关原文。
+function upstreamError(error) {
+    const detail = [error?.code, error?.type, error?.message, typeof error === 'string' ? error : ''].join(' ');
+    if (/rate[ _-]?limit|too many requests|限流/i.test(detail)) return new Error('多模态上游请求被限流');
+    if (/timed?\s*out|超时/i.test(detail)) return new Error('多模态上游请求超时');
+    if (/unauthorized|authentication|invalid_api_key|鉴权/i.test(detail)) return new Error('多模态上游鉴权失败');
+    return new Error('多模态上游返回错误');
+}
+
+function readChoice(data) {
+    let frame;
+    try {
+        frame = JSON.parse(data);
+    } catch {
+        throw new Error('多模态响应 JSON 格式异常');
+    }
+    if (frame?.error) throw upstreamError(frame.error);
+    const choice = frame?.choices?.find(item => (item.index ?? 0) === 0);
+    const reason = String(choice?.finish_reason ?? '').trim().toLowerCase();
+    if (ABNORMAL_FINISH.has(reason)) throw new Error(`多模态响应异常结束：${reason}`);
+    return choice;
+}
+
+// 部分网关即使收到 stream:false 也返回 SSE，甚至仍标注为 application/json。
+async function readDescription(response) {
+    const body = (await response.text()).trim();
+    if (response.ok === false) throw new Error(`多模态上游请求失败：HTTP ${response.status}`);
+    if (body.startsWith('{')) return extractText(readChoice(body)?.message?.content).trim();
+
+    let text = '';
+    let complete = false;
+    for (const line of body.split(/\r\n|\n|\r/)) {
+        if (/^event:\s*error\s*$/i.test(line)) throw new Error('多模态上游返回错误事件');
+        if (!line.startsWith('data:')) continue;
+        const data = line.slice(5).trim();
+        if (!data) continue;
+        if (data === '[DONE]') {
+            complete = true;
+            break;
+        }
+        const choice = readChoice(data);
+        if (!choice) continue; // e.g. usage-only frame
+        const message = extractText(choice.message?.content);
+        if (message.trim()) text = message;
+        else text += extractText(choice.delta?.content);
+        if (String(choice.finish_reason ?? '').trim()) complete = true;
+    }
+    if (!complete) throw new Error('多模态响应格式异常或流提前结束');
+    return text.trim();
+}
+
+// 每次尝试独立计时，覆盖连接和读取正文。单次超时允许重试，调用方取消则终止整组。
+async function requestDescription(fetch, endpoint, options) {
+    const deadline = AbortSignal.timeout(60_000);
+    const signal = options.signal ? AbortSignal.any([options.signal, deadline]) : deadline;
+    try {
+        const response = await fetch(endpoint, { ...options, signal });
+        return await readDescription(response);
+    } catch (error) {
+        if (deadline.aborted) throw new Error('多模态转写请求超时（60 秒）');
+        throw error;
+    }
+}
+
+module.exports = { readDescription, requestDescription };
```

**File**: `Plugin/ImageProcessor/reidentify_image.js` (modified, +4/-10)
```diff
@@ -1,6 +1,7 @@
 // reidentify_media.js
 const fs = require('fs').promises;
 const path = require('path');
+const { requestDescription } = require('./readDescription');
 const dotenv = require('dotenv');
 const crypto = require('crypto'); // 尽管主要用于查找，但保持一致性
 
@@ -121,6 +122,7 @@ async function reidentifyMediaByBase64Key(base64Key) {
 
           const payload = {
               model: multiModalModelName,
+              stream: false,
               messages: [
                   {
                       role: "user",
@@ -142,20 +144,12 @@ async function reidentifyMediaByBase64Key(base64Key) {
               console.log(`[Reidentify] 使用 Thinking Budget: ${multiModalModelThinkingBudget}`);
           }
 
-          const fetchResponse = await fetch(`${apiUrl}/v1/chat/completions`, {
+          const descriptionContent = await requestDescription(fetch, `${apiUrl}/v1/chat/completions`, {
               method: 'POST',
-              headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${apiKey}` },
+              headers: { 'Content-Type': 'application/json', 'Accept': 'application/json', 'Authorization': `Bearer ${apiKey}` },
               body: JSON.stringify(payload),
           });
 
-           if (!fetchResponse.ok) {
-               const errorText = await fetchResponse.text();
-               throw new Error(`API 调用失败 (尝试 ${attempt}): ${fetchResponse.status} ${fetchResponse.statusText} - ${errorText}`);
-           }
-
-           const result = await fetchResponse.json();
-           const descriptionContent = result.choices?.[0]?.message?.content?.trim();
-
            if (descriptionContent && descriptionContent.length >= 50) { // 要求描述至少50字符
                newDescription = descriptionContent;
                console.log(`[Reidentify] 媒体 (Base64 Key 部分: ${base64Key.substring(0, 30)}...) 重新识别成功 (尝试 #${attempt})。长度: ${newDescription.length}`);
```

**File**: `tests/imageProcessorUpstream.test.js` (modified, +135/-12)
```diff
@@ -6,37 +6,160 @@ const fs = require('node:fs/promises');
 const path = require('node:path');
 const http = require('node:http');
 const trust = require('../modules/trustRuntime');
+const { readDescription } = require('../Plugin/ImageProcessor/readDescription');
 
-test('ImageProcessor uses the host upstream without plugin credentials on a cache miss', async t => {
+async function setup(t, respond) {
     // Load a separate plugin instance so its SQLite cache stays out of the running service.
     const dir = await fs.mkdtemp(path.join(__dirname, 'image-processor-'));
     const file = path.join(dir, 'image-processor.js');
     await fs.copyFile(require.resolve('../Plugin/ImageProcessor/image-processor'), file);
+    await fs.copyFile(require.resolve('../Plugin/ImageProcessor/readDescription'), path.join(dir, 'readDescription.js'));
     const processor = require(file);
     t.after(async () => {
         await processor.shutdown();
         await fs.rm(dir, { recursive: true, force: true });
     });
 
+    const server = http.createServer(respond);
+    await new Promise(resolve => server.listen(0, '127.0.0.1', resolve));
+    t.after(() => { server.close(); server.closeAllConnections(); });
+    t.mock.method(trust, 'upstream', () => ({
+        apiUrl: `http://127.0.0.1:${server.address().port}/`, apiKey: 'test-only'
+    }));
+    await processor.initialize({ MultiModalModel: 'vision', MultiModalPrompt: 'Describe' });
+    return processor;
+}
+
+const messages = [{ role: 'user', content: [
+    { type: 'image_url', image_url: { url: 'data:image/png;base64,AQID' } }
+] }];
+const description = 'A blue square next to a red circle.';
+
+test('ImageProcessor uses the host upstream without plugin credentials on a cache miss', async t => {
     const calls = [];
-    const description = 'A blue square next to a red circle.';
-    const server = http.createServer((req, res) => {
+    const processor = await setup(t, (req, res) => {
         calls.push([req.url, req.headers.authorization]);
         req.resume();
         res.setHeader('Content-Type', 'application/json');
         res.end(JSON.stringify({ choices: [{ message: { content: description } }] }));
     });
-    await new Promise(resolve => server.listen(0, '127.0.0.1', resolve));
-    t.after(() => server.close());
-    t.mock.method(trust, 'upstream', () => ({
-        apiUrl: `http://127.0.0.1:${server.address().port}/`, apiKey: 'test-only'
-    }));
-    await processor.initialize({ MultiModalModel: 'vision', MultiModalPrompt: 'Describe' });
-    const messages = [{ role: 'user', content: [
-        { type: 'image_url', image_url: { url: 'data:image/png;base64,AQID' } }
-    ] }];
     const first = await processor.processMessages(messages);
     assert.ok(first[0].content[0].text.includes(description));
     assert.deepEqual(await processor.processMessages(messages), first);
     assert.deepEqual(calls, [['/v1/chat/completions', 'Bearer test-only']]);
 });
+
+test('三路同图并发共用一次 SSE 回包，召回和聊天各自保留编号与格式', async t => {
+    const payloads = [];
+    const processor = await setup(t, async (req, res) => {
+        let body = '';
+        for await (const chunk of req) body += chunk;
+        payloads.push(JSON.parse(body));
+        // Some gateways leave the JSON header in place when returning SSE.
+        res.setHeader('Content-Type', 'application/json');
+        res.write(': keep-alive\r\n\r\ndata: {"choices":[{"delta":{"reasoning_content":"private"}}]}\r\n\r\n');
+        res.write('data: {"choices":[{"delta":{"content":"A blue square "}}]}\r\n\r\n');
+        res.end('data:{"choices":[{"delta":{"content":"next to a red circle."}}]}\n\ndata: [DONE]\n\n');
+    });
+    const twice = [{ role: 'user', content: [...messages[0].content, ...messages[0].content] }];
+    // 独立请求并发进入，即使单条消息的并发配置为 1 也能覆盖三个等待者。
+    const [recall, chat, preview] = await Promise.all([
+        processor.processMessages(messages, { forRecall: true }),
+        processor.processMessages(twice),
+        processor.processMessages(messages, { forRecall: true })
+    ]);
+    assert.deepEqual(preview, recall);
+    assert.equal(recall[0].content[0].text, `媒体 1：${description}`);
+    assert.ok(chat[0].content[0].text.includes(`[MULTIMODAL_DATA_1_Info: ${description}]\n[MULTIMODAL_DATA_2_Info: ${description}]`));
+    assert.deepEqual(await processor.processMessages(twice), chat);
+    assert.equal(payloads.length, 1);
+    assert.equal(payloads[0].stream, false);
+});
+
+test('首个请求取消后，并发等待者仍能完成转写并写入缓存', { timeout: 5000 }, async t => {
+    let started;
+    const request = new Promise(resolve => { started = resolve; });
+    let calls = 0;
+    const processor = await setup(t, (req, res) => {
+        calls++;
+        req.resume();
+        started(res);
+    });
+    const controller = new AbortController();
+    const first = processor.processMessages(messages, { signal: controller.signal });
+    const res = await request;
+    const second = processor.processMessages(messag
```

#### Recent Merged Pull Requests:
- **PR #744** (2026-12-19): fix(plugins): 统一补齐插件 configSchema 配置契约与文档对齐，修复管理面板描述解析及 JEV 跨仓单测 (@infinite-vector)
- **PR #743** (2026-12-19): fix(ImageProcessor): 合并同图并发转写，兼容上游返回的 SSE (@miaotouy)
- **PR #742** (2026-12-19): fix: Loop Compaction 请求入口阻塞等待期间提前建立 SSE 并持续保活 (@Tallyclone)
- **PR #741** (2026-12-19): feat(BilibiliFetch): 补齐 v2.7.0 番剧 JEV 路由与 180s 超时提示词契约对齐 (@infinite-vector)
- **PR #739** (2026-12-18): feat(AsyncToolRunner): 任意工具放到后台运行，完成后按异步插件回调写回结果 (@CI-IISATO)
- **PR #738** (2026-12-18): feat(BilibiliFetch): 对齐 v2.6.0 JEV 语义路由与官方提示词手册并修复 Windows 单测文件锁 (@infinite-vector)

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

## X. Loop Compaction 请求入口阻塞等待期间提前建立 SSE 并持续保活

**RULE**:
When implementing operations in `modules/chatCompletionHandler.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lioensky/VCPToolBox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `12d0fd89`: Loop Compaction 请求入口阻塞等待期间提前建立 SSE 并持续保活. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `modules/chatCompletionHandler.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
function createCompactionKeepAlive({
  res,
  signal,
  stream,
  isAborted = () => Boolean(signal?.aborted),
  onPulse = null,
  intervalMs = 10000,
  setIntervalFn = setInterval,
  clearIntervalFn = clearInterval,
}) {
  let compactionTimer = null;
  const stop = () => {
    if (compactionTimer !== null) {
      clearIntervalFn(compactionTimer);
      compactionTimer = null;
    }
    signal?.removeEventListener?.('abort', stop);
    res?.off?.('close', stop);
    res?.off?.('finish', stop);
  };
  const start = () => {
    if (!stream || compactionTimer !== null || res.headersSent ||
        res.writableEnded || res.destroyed || isAborted()) return;
    res.status(200);
    res.setHeader('Content-Type', 'text/event-stream');
    res.setHeader('Cache-Control', 'no-cache, no-transform');
    res.setHeader('X-Accel-Buffering', 'no');
    res.flushHeaders?.();
    const pulse = () => {
      if (res.writableEnded || res.destroyed || isAborted()) {
        stop();
        return;
      }
      onPulse?.();
      if (res.writableNeedDrain) return;
      try {
        res.write(': vcp-compaction-keepalive\n\n');
        res.flush?.();
      } catch
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
      if (await loopCompaction?.atRequestStart({
      })) {
        throwIfRequestAborted();
      if (!res.headersSent) {
          res.status(200);
          res.setHeader('Content-Type', 'text/event-stream');
          res.setHeader('Cache-Control', 'no-cache');
          res.setHeader('Connection', 'keep-alive');
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `12d0fd89` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
