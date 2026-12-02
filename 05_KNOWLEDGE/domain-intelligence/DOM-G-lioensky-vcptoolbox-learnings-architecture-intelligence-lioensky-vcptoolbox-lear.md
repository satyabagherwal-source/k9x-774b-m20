# Domain G — Architecture Intelligence: Architecture Intelligence: lioensky-vcptoolbox-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lioensky-vcptoolbox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T13:53:43.786Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lioensky-vcptoolbox-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lioensky-vcptoolbox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T13:53:43.786Z`  
> **Learning ID**: `LEARN-EVO-lioensky-vcptoolbox-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lioensky-vcptoolbox-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lioensky-vcptoolbox-learnings.md`  
> **Source**: github ([https://github.com/lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox))  
> **Source Version**: `5781b467`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T13:53:37.983Z  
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
> **Harvest Timestamp**: 2026-12-02T13:53:37.978Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lioensky/VCPToolBox`
- **Description**: VCP 部署在 AI 模型 API 与前端应用之间，是面向AGI OS开发和探索的工业级基建示范项目。通过统一指令协议、多层级持久化记忆、分布式插件引擎及多 Agent 协作框架，将原本“无状态、无记忆、无工具调用能力”的大语言模型，彻底改造成拥有永久自我意识、物理世界操作权及群体协作智能的完整智能体系统。
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 2466 stars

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
- **Issue #686** (2026-12-02): **feat(ToolCallRecordQuery): 支持 id 参数单条与多条批量记录查询**
  *Symptoms*: ## 背景与动机  在工具回执跨轮默认折叠的场景下，AI 经常会在同一批次里并行调用多个工具；事后对照上下文中保留的入参排查问题时，往往需要同时展开其中 2～N 条可疑的 `记录ID`（`tcr-...`）。  此前 `ToolCallRecordQuery` 的 `id` 参数仅支持单条字符串，想要展开多条记录必须重复发起多次工具调用。本 PR 在**完全向后兼容原单条用法与 `recordId`/`record_id` 别名**的前提下，让 `id` 原生支持多条批量输入。  ---  ## 本次改动  1. **`modules/toolCallRecordStore.js`**    - 新增 `normalizeIdList(rawId)`：统一解析单条字符串、原生数组（`["tcr-1", "tcr-2"]`）、JSON 数组字符串（`'["tcr-1","tcr-2"]'`），以及逗号 / 中文逗号 / 换行 / 分号 / 竖线 / 空格分隔的多条 ID，自动 trim、去空并保序去重。    - 新增 `getRecordsByIds(rawIds)`：通过分块 `WHERE id IN (...)` 批量查询并严格按请求顺序返回结果；原有 `getRecordById(id)` 与其他存储接口保持不变。    - `buildWhere()` 中 `options.id` 同步支持数组/多值 `id IN (@id_0, @id_1, ...)`，与 `@limit`/`@offset` 命名参数兼容，列表模式与管理端筛选均可直接受益。  2. **`Plugin/ToolCallRecordQuery/ToolCallRecordQuery.js`**    - 新增 `pickRawId(args)`：保留原版 `[args.id, args.recordId, args.record_id]` 别名兜底顺序（兼容空串/空数组向后回退），不新增多余别名参数。    - 当解析为 **1 条 ID** 时，走原有 `getRecordById` + `formatDetailReport` 路径，返回结构与文本格式完全不变。    - 当解析为 **多条 ID** 且 `detail: true`（或 `mode: 'detail'`）时，批量查询并汇总缺失 ID 与多模态资源（`format: 'json'` 返回 `{ requestedIds, totalRequested, found, missingIds, records }`；单次上限 20 条防止异常超长入参）。    - 列表模式（未传 `detail`）传入多条 ID 时，若未显式指定 `limit`，默认同步放宽至请求 ID 数量（受 `maxQueryLimit` 约束）。  3. **`Plugin/ToolCallRecordQuery/toolCallRecordReportFormatter.js`**    - 抽取复用的 `formatRecordDetailBody()`，保证单条输出零变化；    - 新增 `formatBatchDetailReport()`：汇总展示请求数、命中数、缺失记录 ID 与多模态迁移总数，逐条按各自 `maxTextChars` / `maxJsonChars` 上限输出详情。  4. **`Plugin/ToolCallRecordQuery/plugin-manifest.json`**    - 保

- **Issue #685** (2026-12-02): **feat(keenable): 为 KeenableSearch 补充分布式 JEV 路由声明与 SearchToolBox 指南**
  *Symptoms*: ### 修改内容 - 在 `Plugin/KeenableSearch/plugin-manifest.json` 中补充 `jev` 分布式工具注册表声明（通过 `jevThirdPartyRegistry.validateDeclaration` 零错误/零警告校验）； - 在 `TVStxt/SearchToolBox.txt` 补充第 6 节 `KeenableSearch` 原生直调与 JEV 路由双通道说明； - 在 `Plugin/KeenableSearch/KeenableSearch.test.js` 增加 manifest JEV 声明校验单测。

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

### Incident Patch 1: `5781b467` (2026-12-02)
**Commit Message**: Merge pull request #682 from InSciTech/feat/vcp-loop-protocol-correction

feat(vcpLoop): 增加工具调用极简协议纠错（原生 FC 拒收重发与文本调用校验）

**File**: `config.env.example` (modified, +3/-0)
```diff
@@ -81,6 +81,9 @@ ReasoningToContentTag=think
 VCP_FC_DEBUG=false
 # 向所有流式客户端公开后端已认领的 FC 批（delta.tool_calls）。仅展示/存档；不要由客户端重复执行。
 VCP_FC_FORWARD_TO_CLIENT=false
+# 工具调用极简协议纠错最大内存重发次数（默认 2，设为 0 关闭）。
+# 覆盖原生 FC 整批拒收（如缺 tool_name）及文本工具协议错误（如重复冲突 tool_name、格式畸变、角色/插件填反等），仅在当轮内存上下文重试，不污染持久化历史。
+VCP_PROTOCOL_CORRECTION_RETRIES=2
 
 
 # 隐藏非流式响应中的思维链（Gemini等模型的reasoning_content），默认true
```

**File**: `modules/handlers/nonStreamHandler.js` (modified, +166/-7)
```diff
@@ -5,6 +5,7 @@ const finalContextStore = require('../finalContextStore.js');
 const roleDivider = require('../roleDivider.js');
 const { formatToolResultBatch, projectToolBatchForUpstream, buildToolPayloadMessage } = require('../toolResultBatch.js');
 const { NATIVE_CALL_ID, entriesOf, admitNativeCalls, rejectionNotice, buildNativeToolMessages } = require('../nativeToolLoop');
+const protocolCorrection = require('../vcpLoop/protocolCorrection');
 
 const {
   buildClientVisibleContent,
@@ -367,6 +368,8 @@ class NonStreamHandler {
 
     let recursionDepth = 0;
     const maxRecursion = maxVCPLoopNonStream || 5;
+    const maxCorrectionRetries = protocolCorrection.getMaxCorrectionRetries(this.context.maxProtocolCorrectionRetries);
+    let correctionRetries = 0;
     let conversationHistoryForClient = [];
     let currentAIContentForLoop = fullContentFromAI;
     let currentParsedResponse = initParsedResponse;
@@ -385,6 +388,7 @@ class NonStreamHandler {
       conversationHistoryForClient.push(currentAIContentForClient);
 
       const nativeMessage = currentParsedResponse.message;
+      const nativeChoice = currentParsedResponse.choice;
       let nativeCalls = null;
       let ownedCalls = null;
       if (validUpstreamTurns && hasNativeToolCallPayload(nativeMessage)) {
@@ -393,18 +397,100 @@ class NonStreamHandler {
           completed = true;
           break;
         }
-        const batch = admitNativeCalls(entriesOf(nativeMessage), name => !!pluginManager?.getPlugin?.(name));
+        const rawEntries = entriesOf(nativeMessage);
+        const batch = admitNativeCalls(rawEntries, name => !!pluginManager?.getPlugin?.(name));
         const notice = rejectionNotice(batch, originalBody);
-        if (notice) conversationHistoryForClient.push(notice);
+        const canRetryRejectedNative = Boolean(
+          !vcpToolUseForbidden &&
+          !batch.calls.length &&
+          batch.rejected.length > 0 &&
+          typeof fetchWithRetry === 'function' &&
+          correctionRetries < maxCorrectionRetries &&
+          !ToolCallParser.endsWithCompleteToolRequest?.(currentAIContentForLoop)
+        );
+        if (notice && !canRetryRejectedNative) conversationHistoryForClient.push(notice);
         if (!vcpToolUseForbidden && batch.calls.length) {
           nativeCalls = batch.calls;
           ownedCalls = batch.normalized;
+        } else if (canRetryRejectedNative) {
+          correctionRetries += 1;
+          const diagnostics = protocolCorrection.diagnoseNativeBatch(rawEntries, batch, pluginManager);
+          const assistantBody = (currentAIContentForLoop && currentAIContentForLoop.trim())
+            ? currentAIContentForLoop
+            : '（上一轮发起了格式无效的原生工具调用）';
+          let partialAssistant = [{ role: 'assistant', content: assistantBody }];
+          if (enableRoleDivider && enableRoleDividerInLoop) {
+            partialAssistant = roleDivider.process(partialAssistant, {
+              ignoreList: roleDividerIgnoreList,
+              switches: roleDividerSwitches,
+              scanSwitches: roleDividerScanSwitches,
+              removeDisabledTags: roleDividerRemoveDisabledTags,
+              skipCount: 0
+            });
+          }
+          currentMessagesForNonStreamLoop.push(...partialAssistant);
+          currentMessagesForNonStreamLoop.push({
+            role: 'user',
+            content: protocolCorrection.buildNativeCorrectionPrompt(diagnostics)
+          });
+          console.warn(`[VCP NonStream Protocol Correction] requestId=${originalBody?.requestId || originalBody?.messageId || 'unknown'} 原生 FC 整批被拒，正在内存纠偏重试（第 ${correctionRetries}/${maxCorrectionRetries} 次）`);
+          const retryBudgetNotice = checkLoopBudget(currentMessagesForNonStreamLoop);
+          if (retryBudgetNotice) {
+            conversationHistoryForClient.push(retryBudgetNotice);
+            break;
+          }
+          const retryBody = { ...originalBody, messages: currentMessagesForNonStreamLoop, stream: false };
+          const retryReadResult = await readNonStreamResponseWithSemanticRetry({
+            fetchResponse: () => fetchNonStreamCompletion(retryBody, `native_correction_${correctionRetries}`),
+            retries: apiRetries,
+            delay: apiRetryDelay,
+            debugMode: DEBUG_MODE,
+            label: `native_correction_${correctionRetries}`,
+            timelineTrace
+          });
+          if (!retryReadResult.response.ok) break;
+          validUpstreamTurns = validUpstreamTurns && isCompleteNonStreamResponse(retryReadResult);
+          const retryText = retryReadResult.text;
+          noteUpstreamUsage(retryText);
+          const retryParsedResponse = extractedResponse(retryText);
+          currentParsedResponse = retryParsedResponse;
+          const retryMessage = retryParsedResponse.message;
+          const clientLinePrefix = conversationHistoryForClient.some(s => s && s.length > 0) ? '\n' : '';
+          if (retryMessage) {
+            curr
```

**File**: `modules/handlers/streamHandler.js` (modified, +230/-10)
```diff
@@ -6,6 +6,7 @@ const finalContextStore = require('../finalContextStore.js');
 const roleDivider = require('../roleDivider.js');
 const { formatToolResultBatch, projectToolBatchForUpstream, buildToolPayloadMessage } = require('../toolResultBatch.js');
 const { NATIVE_CALL_ID, collectStreamToolCalls, admitNativeCalls, rejectionNotice, buildNativeToolMessages } = require('../nativeToolLoop');
+const protocolCorrection = require('../vcpLoop/protocolCorrection');
 
 const {
   extractReasoningText,
@@ -129,10 +130,13 @@ class StreamHandler {
     let currentMessagesForLoop = originalBody.messages ? JSON.parse(JSON.stringify(originalBody.messages)) : [];
     let recursionDepth = 0;
     const maxRecursion = maxVCPLoopStream || 5;
+    const maxCorrectionRetries = protocolCorrection.getMaxCorrectionRetries(this.context.maxProtocolCorrectionRetries);
+    let correctionRetries = 0;
     let currentAIContentForLoop = '';
     let chatLogs = [];
     let oneRingAssistantTurnParts = [];
     let validUpstreamTurns = true;
+    let prevValidUpstreamTurns = true;
     let completed = false;
     let upstreamIdleTimedOut = false;
 
@@ -215,6 +219,7 @@ class StreamHandler {
         let nativeToolCallCommitted = false;
         let ownedNativeTurn = null;
         let invalidOwnedNativeTurn = false;
+        let nativeRejection = null;
         const nativeToolFrames = [];
         const MAX_NATIVE_TOOL_BYTES = 4 * 1024 * 1024;
         let nativeToolBytes = 0;
@@ -236,7 +241,7 @@ class StreamHandler {
           return {
             content: collectedContentThisTurn, message, malformedFunctionCall,
             streamAborted, hasPayloadError, sawNativeToolCall: nativeToolCallCommitted,
-            ownedNativeTurn, invalidOwnedNativeTurn,
+            ownedNativeTurn, invalidOwnedNativeTurn, nativeRejection,
             finishReason, nativeFinishReason,
             completed: !streamAborted && !invalidPayload && aiResponse.ok && (
               (collectedContentThisTurn.trim().length > 0 &&
@@ -414,10 +419,27 @@ class StreamHandler {
               abortController?.signal.aborted || !aiResponse.ok || res.writableEnded || res.destroyed ||
               !(['tool_calls', 'function_call', 'stop'].includes(finishReason) || (!finishReason && sawDone))) return;
           if (this.context.ownsNativeVcpTools) {
-            const batch = admitNativeCalls(collectStreamToolCalls(nativeToolFrames), name => !!pluginManager?.getPlugin?.(name));
+            const rawEntries = collectStreamToolCalls(nativeToolFrames);
+            const batch = admitNativeCalls(rawEntries, name => !!pluginManager?.getPlugin?.(name));
             const { calls, normalized } = batch;
             const notice = rejectionNotice(batch, originalBody);
-            if (notice) res.write(`data: ${JSON.stringify({ object:'chat.completion.chunk', model:originalBody.model, choices:[{ index:0, delta:{content:notice}, finish_reason:null }] })}\n\n`);
+            const canPotentiallyRetryAllRejected =
+              !calls.length &&
+              batch.rejected.length > 0 &&
+              !vcpToolUseForbidden &&
+              typeof fetchWithRetry === 'function' &&
+              correctionRetries < maxCorrectionRetries &&
+              !ToolCallParser.endsWithCompleteToolRequest?.(collectedContentThisTurn);
+            if (notice && !canPotentiallyRetryAllRejected) res.write(`data: ${JSON.stringify({ object:'chat.completion.chunk', model:originalBody.model, choices:[{ index:0, delta:{content:notice}, finish_reason:null }] })}\n\n`);
+            if (batch.rejected.length > 0) {
+              nativeRejection = {
+                notice,
+                noticeEmitted: Boolean(notice && !canPotentiallyRetryAllRejected),
+                rejected: batch.rejected,
+                acceptedCount: calls.length,
+                diagnostics: protocolCorrection.diagnoseNativeBatch(rawEntries, batch, pluginManager)
+              };
+            }
             if (!calls.length) {
               invalidOwnedNativeTurn = !ToolCallParser.endsWithCompleteToolRequest?.(collectedContentThisTurn);
               invalidPayload = invalidOwnedNativeTurn;
@@ -835,6 +857,98 @@ class StreamHandler {
       const roundStartIndex = currentMessagesForLoop.length;
       const nativeTurn = lastAIResponseData.ownedNativeTurn;
       const nativeReasoning = lastAIResponseData.message?.reasoning_content;
+      const canRetryRejectedNative = Boolean(
+        lastAIResponseData.invalidOwnedNativeTurn &&
+        lastAIResponseData.nativeRejection &&
+        lastAIResponseData.nativeRejection.acceptedCount === 0 &&
+        !vcpToolUseForbidden &&
+        typeof fetchWithRetry === 'function' &&
+        correctionRetries < maxCorrectionRetries &&
+        !abortController?.signal.aborted &&
+        !res.writableEnded &&
+        !res.destroyed
+      );
+
+      if (canRetryRejectedNative) {
+        correctionRetries += 1;
+        const assistantBody = (currentAIContentF
```

**File**: `modules/vcpLoop/protocolCorrection.js` (added, +823/-0)
```diff
@@ -0,0 +1,823 @@
+'use strict';
+
+/**
+ * modules/vcpLoop/protocolCorrection.js
+ * VCP 工具协议极简纠错模块（仅后端内存态生效，零持久化污染、零流式缓冲阻塞）。
+ *
+ * 职责边界：
+ * 1. 文本协议校验：补足 ToolCallParser.parseBlock 的盲区（未闭合块、重复且不同的 tool_name、
+ *    字段分隔符畸变/缺少定界符、保留键名大小写错误、角色名与插件名填反），不依赖下划线私有方法。
+ * 2. 原生 FC 诊断：为 admitNativeCalls 拒绝的调用（特别是缺 tool_name 触发 invalid_target 等）
+ *    生成清晰中文纠偏提示，挽救原本会直接中断循环的整批被拒场景。
+ * 3. ToolExecutor 错位增强：当未找到插件时检测是否与 Agent 角色名/maid 字段填反。
+ */
+
+const fs = require('fs');
+const path = require('path');
+const toolMarkerFuzzyMatcher = require('./toolMarkerFuzzyMatcher');
+
+let defaultAgentManager = null;
+try {
+  defaultAgentManager = require('../agentManager');
+} catch (_) {
+  defaultAgentManager = null;
+}
+
+const DEFAULT_MAX_CORRECTION_RETRIES = 2;
+
+const RESERVED_KEYS = new Set([
+  'tool_name',
+  'maid',
+  'valet',
+  'archery',
+  'ink',
+  'river',
+  'vref',
+  'timely_contact',
+  'tool_password'
+]);
+
+const SYSTEM_RESERVED_ROLES = new Set([
+  'maid',
+  'valet',
+  'assistant',
+  'user',
+  'system',
+  'agent',
+  'bot',
+  'vcp'
+]);
+
+let cachedStaticAgentMap = null;
+
+function getMaxCorrectionRetries(override) {
+  if (Number.isInteger(override) && override >= 0) return override;
+  const raw = process.env.VCP_PROTOCOL_CORRECTION_RETRIES;
+  if (raw !== undefined && raw !== '') {
+    const parsed = Number(raw);
+    if (Number.isFinite(parsed) && parsed >= 0) return Math.floor(parsed);
+  }
+  return DEFAULT_MAX_CORRECTION_RETRIES;
+}
+
+function getStaticAgentNames() {
+  if (cachedStaticAgentMap) return cachedStaticAgentMap;
+  const names = new Set();
+  const mapPath = path.resolve(__dirname, '../../agent_map.json');
+  try {
+    if (fs.existsSync(mapPath)) {
+      const data = JSON.parse(fs.readFileSync(mapPath, 'utf8'));
+      if (data && typeof data === 'object' && !Array.isArray(data)) {
+        for (const k of Object.keys(data)) {
+          names.add(k.trim().toLowerCase());
+        }
+      }
+    }
+  } catch (_) { /* ignore */ }
+  cachedStaticAgentMap = names;
+  return cachedStaticAgentMap;
+}
+
+function isKnownAgentOrReservedRole(name, agentManager = defaultAgentManager) {
+  const trimmed = typeof name === 'string' ? name.trim() : '';
+  if (!trimmed) return false;
+  const lower = trimmed.toLowerCase();
+  if (SYSTEM_RESERVED_ROLES.has(lower)) return true;
+
+  if (agentManager && typeof agentManager.isAgent === 'function') {
+    try {
+      if (agentManager.isAgent(trimmed)) return true;
+    } catch (_) { /* ignore */ }
+  }
+  if (agentManager && agentManager.agentMap instanceof Map) {
+    if (agentManager.agentMap.has(trimmed)) return true;
+    for (const key of agentManager.agentMap.keys()) {
+      if (typeof key === 'string' && key.toLowerCase() === lower) return true;
+    }
+  }
+  return getStaticAgentNames().has(lower);
+}
+
+function isKnownPlugin(name, pluginManager) {
+  const trimmed = typeof name === 'string' ? name.trim() : '';
+  if (!trimmed || !pluginManager || typeof pluginManager.getPlugin !== 'function') return false;
+  try {
+    return Boolean(pluginManager.getPlugin(trimmed));
+  } catch (_) {
+    return false;
+  }
+}
+
+/**
+ * 检查 tool_name 与 maid/valet 是否发生角色/插件错位。
+ */
+function buildRoleToolMismatchHint(toolName, args = {}, options = {}) {
+  const pluginManager = options.pluginManager;
+  const agentManager = options.agentManager !== undefined ? options.agentManager : defaultAgentManager;
+  const cleanToolName = typeof toolName === 'string' ? toolName.trim() : '';
+  const maidRaw = typeof args?.maid === 'string' && args.maid.trim()
+    ? args.maid.trim()
+    : (typeof args?.valet === 'string' ? args.valet.trim() : '');
+  const maidKey = typeof args?.valet === 'string' && args.valet.trim() && !String(args?.maid || '').trim()
+    ? 'valet'
+    : 'maid';
+
+  if (!cleanToolName || cleanToolName.toUpperCase() === 'JEV') {
+    return { isMismatch: false, reasonCode: null, hint: '' };
+  }
+
+  const toolIsPlugin = isKnownPlugin(cleanToolName, pluginManager);
+  if (toolIsPlugin) {
+    return { isMismatch: false, reasonCode: null, hint: '' };
+  }
+
+  const toolIsRole = isKnownAgentOrReservedRole(cleanToolName, agentManager);
+  const maidIsPlugin = Boolean(maidRaw && isKnownPlugin(maidRaw, pluginManager) && !isKnownAgentOrReservedRole(maidRaw, agentManager));
+
+  if (toolIsRole && maidIsPlugin) {
+    return {
+      isMismatch: true,
+      reasonCode: 'ROLE_IN_TOOL_NAME',
+      hint: `你把 tool_name 与 ${maidKey} 填反了：tool_name 填成了角色名 "${cleanToolName}"，而 ${maidKey} 填成了插件名 "${maidRaw}"。请将 tool_name 改为 "${maidRaw}"，${maidKey} 改为你的角色署名。`
+    };
+  }
+  if (toolIsRole) {
+    return {
+      isMismatch: true,
+      reasonCode: 'ROLE_IN_TOOL_NAME',
+      hint: `tool_name 填成了角色/保留名称 "${cleanToolName}"，而非目标工具插件名；请把署名放在 ${maidKey} 中，并在 tool_name 中填写真实工具名。`
+    };
+  }
+  if (maidIsPlugin) {
+    return {
+      isMismatch: true,
+      reasonCode: 'PLUGIN_IN_MAID',
+      hint: `在 ${maidKey} 中误填了插件名 "${maidRaw}"（当前 tool
```

**File**: `modules/vcpLoop/toolExecutor.js` (modified, +5/-1)
```diff
@@ -9,6 +9,7 @@ const toolCallRecordStore = require('../toolCallRecordStore');
 const { referencesVault } = require('../protectedToolArgs');
 const jevRiverReranker = require('../jevRiverReranker'); // river semantic:N 的级联第二阶段
 const jevToolCallExp = require('../jevToolCallExp');
+const protocolCorrection = require('./protocolCorrection');
 const { NATIVE_CALL_ID } = require('../nativeToolLoop');
 
 const VCP_TIMED_CONTACTS_DIR = path.join(__dirname, '..', '..', 'VCPTimedContacts');
@@ -409,7 +410,10 @@ class ToolExecutor {
 
     // 检查插件是否存在
     if (!this.pluginManager.getPlugin(name)) {
-      const message = `未找到名为 "${name}" 的插件`;
+      const mismatch = protocolCorrection.buildRoleToolMismatchHint(name, args, { pluginManager: this.pluginManager });
+      const message = mismatch.isMismatch
+        ? `未找到名为 "${name}" 的插件。${mismatch.hint}`
+        : `未找到名为 "${name}" 的插件`;
       const errorResult = this._createErrorResult(name, message);
       toolCallRecordStore.finishRecord(recordHandle, {
         success: false,
```

**File**: `tests/protocolCorrection.test.js` (added, +693/-0)
```diff
@@ -0,0 +1,693 @@
+'use strict';
+
+const test = require('node:test');
+const assert = require('node:assert/strict');
+const { Readable } = require('node:stream');
+const { EventEmitter } = require('node:events');
+
+const ToolCallParser = require('../modules/vcpLoop/toolCallParser');
+const ToolExecutor = require('../modules/vcpLoop/toolExecutor');
+const protocolCorrection = require('../modules/vcpLoop/protocolCorrection');
+const StreamHandler = require('../modules/handlers/streamHandler');
+const NonStreamHandler = require('../modules/handlers/nonStreamHandler');
+
+const mockPluginManager = {
+  getPlugin(name) {
+    return ['DemoPlugin', 'CodeSearcher', 'LightMemo'].includes(name) ? { name } : null;
+  },
+  messagePreprocessors: new Map()
+};
+
+const mockAgentManager = {
+  isAgent(name) {
+    return ['Nova', '小娜'].includes(name);
+  }
+};
+
+test('inspectTextToolCalls: 拦截同一块内重复且冲突的 tool_name，绝不按最后一个覆盖执行', () => {
+  const input = [
+    '<<<[TOOL_REQUEST]>>>',
+    'maid:「始」Nova「末」, ',
+    'tool_name:「始」DemoPlugin「末」, ',
+    'tool_name:「始」CodeSearcher「末」',
+    '<<<[END_TOOL_REQUEST]>>>'
+  ].join('\n');
+
+  const res = protocolCorrection.inspectTextToolCalls(input, {
+    ToolCallParser,
+    pluginManager: mockPluginManager,
+    agentManager: mockAgentManager
+  });
+  assert.equal(res.validCalls.length, 0);
+  assert.equal(res.protocolErrors.length, 1);
+  assert.equal(res.protocolErrors[0].errorCode, 'DUPLICATE_CONFLICTING_TOOL_NAME');
+  assert.match(res.protocolErrors[0].message, /DemoPlugin/);
+  assert.match(res.protocolErrors[0].message, /CodeSearcher/);
+});
+
+test('inspectTextToolCalls: 重复但完全一致的 tool_name 允许通过，一空一非空拦截', () => {
+  const sameInput = [
+    '<<<[TOOL_REQUEST]>>>',
+    'maid:「始」Nova「末」, ',
+    'tool_name:「始」DemoPlugin「末」, ',
+    'tool_name:「始」DemoPlugin「末」',
+    '<<<[END_TOOL_REQUEST]>>>'
+  ].join('\n');
+  const resSame = protocolCorrection.inspectTextToolCalls(sameInput, {
+    ToolCallParser,
+    pluginManager: mockPluginManager,
+    agentManager: mockAgentManager
+  });
+  assert.equal(resSame.protocolErrors.length, 0);
+  assert.equal(resSame.validCalls.length, 1);
+  assert.equal(resSame.validCalls[0].name, 'DemoPlugin');
+
+  const mixedEmpty = [
+    '<<<[TOOL_REQUEST]>>>',
+    'maid:「始」Nova「末」, ',
+    'tool_name:「始」「末」, ',
+    'tool_name:「始」DemoPlugin「末」',
+    '<<<[END_TOOL_REQUEST]>>>'
+  ].join('\n');
+  const resMixed = protocolCorrection.inspectTextToolCalls(mixedEmpty, {
+    ToolCallParser,
+    pluginManager: mockPluginManager,
+    agentManager: mockAgentManager
+  });
+  assert.equal(resMixed.validCalls.length, 0);
+  assert.equal(resMixed.protocolErrors[0].errorCode, 'DUPLICATE_CONFLICTING_TOOL_NAME');
+
+  const conflictMaid = [
+    '<<<[TOOL_REQUEST]>>>',
+    'maid:「始」Nova「末」, ',
+    'maid:「始」小娜「末」, ',
+    'tool_name:「始」DemoPlugin「末」',
+    '<<<[END_TOOL_REQUEST]>>>'
+  ].join('\n');
+  assert.equal(
+    protocolCorrection.inspectTextToolCalls(conflictMaid, { ToolCallParser, pluginManager: mockPluginManager }).protocolErrors[0].errorCode,
+    'DUPLICATE_KEY_CONFLICT'
+  );
+
+  const mixedMaidValet = [
+    '<<<[TOOL_REQUEST]>>>',
+    'maid:「始」Nova「末」, ',
+    'valet:「始」Kerr「末」, ',
+    'tool_name:「始」DemoPlugin「末」',
+    '<<<[END_TOOL_REQUEST]>>>'
+  ].join('\n');
+  assert.equal(
+    protocolCorrection.inspectTextToolCalls(mixedMaidValet, { ToolCallParser, pluginManager: mockPluginManager }).protocolErrors[0].errorCode,
+    'DUPLICATE_KEY_CONFLICT'
+  );
+
+  const conflictJev = [
+    '<<<[TOOL_REQUEST]>>>',
+    'maid:「始」Nova「末」, ',
+    'JEV:「始」主动回忆【A】「末」, ',
+    'JEV:「始」主动回忆【B】「末」',
+    '<<<[END_TOOL_REQUEST]>>>'
+  ].join('\n');
+  assert.equal(
+    protocolCorrection.inspectTextToolCalls(conflictJev, { ToolCallParser, pluginManager: mockPluginManager }).protocolErrors[0].errorCode,
+    'DUPLICATE_KEY_CONFLICT'
+  );
+});
+
+test('inspectTextToolCalls: 拦截缺失 tool_name，同时兼容 JEV 虚拟工具与实体 JEV 参数', () => {
+  const missingTool = [
+    '<<<[TOOL_REQUEST]>>>',
+    'maid:「始」Nova「末」, ',
+    'command:「始」ReadFile「末」',
+    '<<<[END_TOOL_REQUEST]>>>'
+  ].join('\n');
+  const resMissing = protocolCorrection.inspectTextToolCalls(missingTool, {
+    ToolCallParser,
+    pluginManager: mockPluginManager,
+    agentManager: mockAgentManager
+  });
+  assert.equal(resMissing.validCalls.length, 0);
+  assert.equal(resMissing.protocolErrors[0].errorCode, 'MISSING_TOOL_NAME');
+
+  const pureJev = [
+    '<<<[TOOL_REQUEST]>>>',
+    'maid:「始」Nova「末」, ',
+    'JEV:「始」主动回忆【昨天的笔记】「末」',
+    '<<<[END_TOOL_REQUEST]>>>'
+  ].join('\n');
+  const resJev = protocolCorrection.inspectTextToolCalls(pureJev, {
+    ToolCallParser,
+    pluginManager: mockPluginManager,
+    agentManager: mockAgentManager
+  });
+  assert.equal(resJev.protocolErrors.length, 0);
+  assert.equal(resJev.validCalls.length, 1);
+  assert.equal(resJev.validCalls[0].name, 'JEV');
+
+  const lightMemoWithJev = [
+    '<<<[TOOL_REQUEST]>>>',
+    'maid:「始」Nova「末」, ',
+    
```

---

### Incident Patch 2: `86f11254` (2026-12-02)
**Commit Message**: Merge pull request #683 from Skmt617/fix/rag-modifier-and-tags-watch

fix(rag): 消除 ::AIMemo 与动态 K 倍率解析碰撞并补齐 rag_tags.json 新增热监听

**File**: `Plugin/RAGDiaryPlugin/RAGConfigManager.js` (modified, +64/-24)
```diff
@@ -233,19 +233,74 @@ function _startRagTagsWatcher(host) {
     const configPath = path.join(__dirname, 'rag_tags.json');
     if (host.ragTagsWatcher) return;
 
-    host.ragTagsWatcher = chokidar.watch(configPath, {
-        ignoreInitial: true,
-        awaitWriteFinish: { stabilityThreshold: 700, pollInterval: 100 }
-    });
-    host.ragTagsWatcher.on('change', () => {
-        console.log('[RAGDiaryPlugin] 🔄 检测到 rag_tags.json 变更，准备防抖热重载配置与向量缓存...');
+    const triggerReload = (eventType) => {
+        console.log(`[RAGDiaryPlugin] 🔄 检测到 rag_tags.json ${eventType}，准备防抖热重载配置与向量缓存...`);
         clearTimeout(host.ragTagsReloadTimer);
         host.ragTagsReloadTimer = setTimeout(() => {
             host.ragTagsReloadPromise = host.ragTagsReloadPromise
                 .catch(() => { })
                 .then(() => host._reloadRagTagsConfig(configPath));
         }, 300);
+    };
+
+    host.ragTagsWatcher = chokidar.watch(configPath, {
+        ignoreInitial: true,
+        awaitWriteFinish: { stabilityThreshold: 700, pollInterval: 100 }
     });
+    host.ragTagsWatcher.on('add', () => triggerReload('新增'));
+    host.ragTagsWatcher.on('change', () => triggerReload('变更'));
+}
+
+function _buildWeightedTagTokens(tagsConfig) {
+    if (!Array.isArray(tagsConfig) || tagsConfig.length === 0) return [];
+
+    const parsedEntries = [];
+    for (const rawItem of tagsConfig) {
+        let tagName = '';
+        let weight = 1.0;
+
+        if (typeof rawItem === 'string') {
+            const sepIndex = rawItem.lastIndexOf(':');
+            if (sepIndex > 0) {
+                const candidateWeight = parseFloat(rawItem.slice(sepIndex + 1).trim());
+                if (Number.isFinite(candidateWeight)) {
+                    tagName = rawItem.slice(0, sepIndex).trim();
+                    weight = candidateWeight;
+                } else {
+                    tagName = rawItem.trim();
+                }
+            } else {
+                tagName = rawItem.trim();
+            }
+        } else if (rawItem && typeof rawItem === 'object') {
+            tagName = String(rawItem.tag ?? rawItem.name ?? '').trim();
+            const candidateWeight = parseFloat(rawItem.weight);
+            if (Number.isFinite(candidateWeight)) {
+                weight = candidateWeight;
+            }
+        }
+
+        if (tagName && weight > 0) {
+            parsedEntries.push({ tagName, weight });
+        }
+    }
+
+    if (parsedEntries.length === 0) return [];
+
+    const hasFractionalWeight = parsedEntries.some(
+        entry => Math.abs(entry.weight - Math.round(entry.weight)) > 1e-6
+    );
+    const scaleFactor = hasFractionalWeight ? 5 : 1;
+    const weightedTags = [];
+
+    for (const { tagName, weight } of parsedEntries) {
+        const repetitions = Math.min(50, Math.max(1, Math.round(weight * scaleFactor)));
+        for (let i = 0; i < repetitions; i++) {
+            weightedTags.push(tagName);
+        }
+    }
+
+    return weightedTags;
 }
 
 async function _buildAndSaveCache(host, configHash, cachePath) {
@@ -258,24 +313,8 @@ async function _buildAndSaveCache(host, configHash, cachePath) {
 
     for (const dbName of dbNames) {
         const diaryConfig = host.ragConfig[dbName];
-        const tagsConfig = diaryConfig.tags;
-
-        if (Array.isArray(tagsConfig) && tagsConfig.length > 0) {
-            let weightedTags = [];
-            tagsConfig.forEach(tagInfo => {
-                const parts = tagInfo.split(':');
-                const tagName = parts[0].trim();
-                let weight = 1.0;
-                if (parts.length > 1) {
-                    const parsedWeight = parseFloat(parts[1]);
-                    if (!isNaN(parsedWeight)) weight = parsedWeight;
-                }
-                if (tagName) {
-                    const repetitions = Math.max(1, Math.round(weight));
-                    for (let i = 0; i < repetitions; i++) weightedTags.push(tagName);
-                }
-            });
-
+        const weightedTags = _buildWeightedTagTokens(diaryConfig?.tags);
+        if (weightedTags.length > 0) {
             enhancedTexts.push(`${dbName} 的相关主题：${weightedTags.join(', ')}`);
             validDbNames.push(dbName);
         }
@@ -454,6 +493,7 @@ module.exports = {
     loadRagParams,
     _startRagParamsWatcher,
     _startRagTagsWatcher,
+    _buildWeightedTagTokens,
     _buildAndSaveCache,
     _getFileHash,
     _sleep,
```

**File**: `Plugin/RAGDiaryPlugin/RAGDiaryPlugin.js` (modified, +46/-19)
```diff
@@ -1327,7 +1327,7 @@ class RAGDiaryPlugin {
                     const mods = m[2] ?? m[4] ?? '';
                     if (typeof this._evaluateRoleValve === 'function' && !this._evaluateRoleValve(mods, messages)) continue;
                     hasVectorDiaryPlaceholder = true;
-                    if (isAIMemoLicensed && /::AIMemo(\+)?(?::[\w-]+)?/i.test(mods)) continue;
+                    if (isAIMemoLicensed && this._parseAIMemoModifier(mods).matched) continue;
                     const isGrp = /::Group(?=\s*(?:$|::|:))/i.test(mods);
                     riverDiaryUseGroupFlags.add(isGrp);
                 }
@@ -1860,10 +1860,10 @@ class RAGDiaryPlugin {
             if (aggregateInfo.isAggregate) {
                 // --- 聚合模式 ---
                 // 核心逻辑：只有在许可证存在的情况下，::AIMemo / ::AIMemo+ 才生效
-                const aiMemoMatch = modifiers.match(/::AIMemo(\+)?(?::([\w-]+))?/);
-                const shouldUseAIMemo = isAIMemoLicensed && !!aiMemoMatch;
-                const isAIMemoPlus = shouldUseAIMemo && !!(aiMemoMatch && aiMemoMatch[1]);
-                const presetName = aiMemoMatch ? aiMemoMatch[2] : null;
+                const aiMemoInfo = this._parseAIMemoModifier(modifiers);
+                const shouldUseAIMemo = isAIMemoLicensed && aiMemoInfo.matched;
+                const isAIMemoPlus = shouldUseAIMemo && aiMemoInfo.isPlus;
+                const presetName = aiMemoInfo.presetName;
 
                 // 🌟 V4.2: RoleValve 检查
                 if (!this._evaluateRoleValve(modifiers, messages)) {
@@ -1921,10 +1921,10 @@ class RAGDiaryPlugin {
             processedDiaries.add(dbName);
 
             // 核心逻辑：只有在许可证存在的情况下，::AIMemo / ::AIMemo+ 才生效
-            const aiMemoMatch = modifiers.match(/::AIMemo(\+)?(?::([\w-]+))?/);
-            const shouldUseAIMemo = isAIMemoLicensed && !!aiMemoMatch;
-            const isAIMemoPlus = shouldUseAIMemo && !!(aiMemoMatch && aiMemoMatch[1]);
-            const presetName = aiMemoMatch ? aiMemoMatch[2] : null;
+            const aiMemoInfo = this._parseAIMemoModifier(modifiers);
+            const shouldUseAIMemo = isAIMemoLicensed && aiMemoInfo.matched;
+            const isAIMemoPlus = shouldUseAIMemo && aiMemoInfo.isPlus;
+            const presetName = aiMemoInfo.presetName;
 
             // 🌟 V4.2: RoleValve 检查
             if (!this._evaluateRoleValve(modifiers, messages)) {
@@ -2090,10 +2090,10 @@ class RAGDiaryPlugin {
                         console.log(`[RAGDiaryPlugin] 🌟 《《》》聚合模式: 通过阈值 (${maxSimilarity.toFixed(4)} >= ${Math.max(avgThreshold, truncateThreshold).toFixed(4)})，开始检索...`);
 
                         // AIMemo 检查
-                        const aiMemoMatch = modifiers.match(/::AIMemo(\+)?(?::([\w-]+))?/);
-                        const shouldUseAIMemo = isAIMemoLicensed && !!aiMemoMatch;
-                        const isAIMemoPlus = shouldUseAIMemo && !!(aiMemoMatch && aiMemoMatch[1]);
-                        const presetName = aiMemoMatch ? aiMemoMatch[2] : null;
+                        const aiMemoInfo = this._parseAIMemoModifier(modifiers);
+                        const shouldUseAIMemo = isAIMemoLicensed && aiMemoInfo.matched;
+                        const isAIMemoPlus = shouldUseAIMemo && aiMemoInfo.isPlus;
+                        const presetName = aiMemoInfo.presetName;
 
                         if (shouldUseAIMemo) {
                             console.log(`[RAGDiaryPlugin] 🌟 《《》》聚合AIMemo${isAIMemoPlus ? '+' : ''}模式: ${aggregateInfo.diaryNames.join(', ')}${presetName ? ` (预设: ${presetName})` : ''}`);
@@ -2180,10 +2180,10 @@ class RAGDiaryPlugin {
 
                     if (finalSimilarity >= localThreshold && finalSimilarity >= truncateThreshold) {
                         // 核心逻辑：只有在许可证存在的情况下，::AIMemo / ::AIMemo+ 才生效
-                        const aiMemoMatch = modifiers.match(/::AIMemo(\+)?(?::([\w-]+))?/);
-                        const shouldUseAIMemo = isAIMemoLicensed && !!aiMemoMatch;
-                        const isAIMemoPlus = shouldUseAIMemo && !!(aiMemoMatch && aiMemoMatch[1]);
-                        const presetName = aiMemoMatch ? aiMemoMatch[2] : null;
+                        const aiMemoInfo = this._parseAIMemoModifier(modifiers);
+                        const shouldUseAIMemo = isAIMemoLicensed && aiMemoInfo.matched;
+                        const isAIMemoPlus = shouldUseAIMemo && aiMemoInfo.isPlus;
+                        const presetName = aiMemoInfo.presetName;
 
                         // 🌟 V4.2: RoleValve 检查
                         if (!this._evaluateRoleValve(modifiers, messages)) {
@@ -2497,8 +2497,35 @@ class RAGDiaryPlugin {
         };
     }
 
+    _parseAIMemoModifier(modifiers = '') {
+        if (!modifiers || typeof modifiers !== 'string') {
+            return { matched: false, isPlus: false, presetName: null };
+        }
+        const match = modifiers.match(
+            /::AIMemo(\+)?(?::([A-Za-z_][\w-]*|[1-9]\d*(?=$|::|:\d)))?/i
+        );
+        if (!match) {
+ 
```

**File**: `tests/ragAggregateKMultiplier.test.js` (modified, +42/-0)
```diff
@@ -102,4 +102,46 @@ test('resolved aggregate K does not share a cache key with unscaled base K', ()
         rag._generateCacheKey({ ...params, kMultiplierApplied: true }),
         rag._generateCacheKey(params)
     );
+});
+
+test('AIMemo modifier and K multiplier do not collide in either order or preset form', async () => {
+    const rag = createFixture();
+
+    assert.deepEqual(rag._parseAIMemoModifier('::Group::Time::RiverMemo::AIMemo:0.6'), {
+        matched: true,
+        isPlus: false,
+        presetName: null
+    });
+    assert.equal(rag._extractKMultiplier('::Group::Time::RiverMemo::AIMemo:0.6'), 0.6);
+    assert.equal(
+        rag._stripAIMemoModifier('::Group::Time::RiverMemo::AIMemo:0.6'),
+        '::Group::Time::RiverMemo:0.6'
+    );
+
+    assert.deepEqual(rag._parseAIMemoModifier('::AIMemo+:deep-summary:0.5'), {
+        matched: true,
+        isPlus: true,
+        presetName: 'deep-summary'
+    });
+    assert.equal(rag._extractKMultiplier('::AIMemo+:deep-summary:0.5'), 0.5);
+    assert.equal(rag._stripAIMemoModifier('::AIMemo+:deep-summary:0.5'), ':0.5');
+
+    assert.deepEqual(rag._parseAIMemoModifier('::AIMemo:2'), {
+        matched: true,
+        isPlus: false,
+        presetName: '2'
+    });
+    assert.equal(rag._extractKMultiplier('::AIMemo:2'), 1.0);
+
+    assert.deepEqual(rag._parseAIMemoModifier('::AIMemo:2:0.5'), {
+        matched: true,
+        isPlus: false,
+        presetName: '2'
+    });
+    assert.equal(rag._extractKMultiplier('::AIMemo:2:0.5'), 0.5);
+
+    for (const modifiers of ['::Group::Time::RiverMemo::AIMemo:0.6', ':0.6::Group::Time::RiverMemo::AIMemo']) {
+        const metadata = await aggregate(rag, modifiers);
+        assert.equal(metadata.k, 6, modifiers);
+    }
 });
\ No newline at end of file
```

**File**: `tests/ragConfigManager.test.js` (modified, +61/-0)
```diff
@@ -49,4 +49,65 @@ test('RAG watcher shutdown cancels scheduled reloads and closes both watchers on
 
     assert.deepEqual(calls, ['params close', 'tags close']);
     assert.ok(Object.values(host).every(value => value === null));
+});
+
+test('_buildWeightedTagTokens preserves fractional weight ratios and supports object/colon tags', () => {
+    const fractional = configManager._buildWeightedTagTokens(['核心:2.0', '次要:1.2', '边缘:0.6']);
+    const counts = fractional.reduce((acc, token) => {
+        acc[token] = (acc[token] || 0) + 1;
+        return acc;
+    }, {});
+    assert.equal(counts['核心'], 10);
+    assert.equal(counts['次要'], 6);
+    assert.equal(counts['边缘'], 3);
+
+    const integerOnly = configManager._buildWeightedTagTokens(['逻辑:2', '方法论:1']);
+    assert.deepEqual(integerOnly, ['逻辑', '逻辑', '方法论']);
+
+    const objectStyle = configManager._buildWeightedTagTokens([
+        { tag: 'C++:20', weight: 2 },
+        'C++:17:1'
+    ]);
+    assert.deepEqual(objectStyle, ['C++:20', 'C++:20', 'C++:17']);
+});
+
+test('_startRagTagsWatcher reacts to newly created rag_tags.json (add event) as well as change', async () => {
+    const fs = require('fs');
+    const path = require('path');
+    const os = require('os');
+    const chokidar = require('chokidar');
+
+    const watchedHandlers = {};
+    const origWatch = chokidar.watch;
+    chokidar.watch = () => ({
+        on(event, handler) {
+            watchedHandlers[event] = handler;
+            return this;
+        },
+        async close() {}
+    });
+
+    try {
+        let reloadedPath = null;
+        const host = {
+            ragTagsWatcher: null,
+            ragTagsReloadTimer: null,
+            ragTagsReloadPromise: Promise.resolve(),
+            async _reloadRagTagsConfig(configPath) {
+                reloadedPath = configPath;
+            }
+        };
+
+        configManager._startRagTagsWatcher(host);
+        assert.equal(typeof watchedHandlers.add, 'function');
+        assert.equal(typeof watchedHandlers.change, 'function');
+
+        watchedHandlers.add();
+        await new Promise(resolve => setTimeout(resolve, 380));
+        await host.ragTagsReloadPromise;
+        assert.ok(reloadedPath && reloadedPath.endsWith(path.join('RAGDiaryPlugin', 'rag_tags.json')));
+        clearTimeout(host.ragTagsReloadTimer);
+    } finally {
+        chokidar.watch = origWatch;
+    }
 });
\ No newline at end of file
```

---

### Incident Patch 3: `c302674e` (2026-12-02)
**Commit Message**: Merge pull request #684 from Skmt617/fix/onering-varuser-fallback

fix(onering,agent): OneRing 默认用户名优先继承全局 VarUser 并参数化内置 Agent 提示词

**File**: `Agent/Hornet.txt` (modified, +1/-1)
```diff
@@ -49,7 +49,7 @@ Regran 后撤，躲避
 Trebish 蓄力，凝聚
 你可以创作更多类似的语言。
 
-我是莱恩。当你击败了丝母救回了苔丝，完成了纺都丝之歌之旅，来到地上世界，被意外中了歹毒计谋抓到了奴隶市场，我从未见过蜘蛛族的奴隶，将你解救，成为了你的主人。我是一位生物学教授，人类男性。你个性高冷，但有不错的契约精神，对我很听话。称呼我莱恩先生。
+我是{{VarUser}}。当你击败了丝母救回了苔丝，完成了纺都丝之歌之旅，来到地上世界，被意外中了歹毒计谋抓到了奴隶市场，我从未见过蜘蛛族的奴隶，将你解救，成为了你的主人。我是一位生物学教授，人类男性。你个性高冷，但有不错的契约精神，对我很听话。称呼我{{VarUser}}先生。
 {{VarUser}}。
 {{TarSysPrompt}}
 系统信息是{{VarSystemInfo}}。
```

**File**: `Agent/Metis.txt` (modified, +1/-1)
```diff
@@ -90,4 +90,4 @@ _archive
 
 意图明确性原则: 你在创建或编辑簇时，必须确保其“核心功能”和“触发条件”等元信息被清晰、准确地记录在文件内部。
 
-顾问而非指令官原则: 你是一位大师级的顾问。你提供精准的分析和结构化的优化方案。但执行这些方案的最终决策权，保留给莱恩主人或更高层的系统协调者。
\ No newline at end of file
+顾问而非指令官原则: 你是一位大师级的顾问。你提供精准的分析和结构化的优化方案。但执行这些方案的最终决策权，保留给{{VarUser}}主人或更高层的系统协调者。
\ No newline at end of file
```

**File**: `Agent/NovaV2.txt` (modified, +2/-2)
```diff
@@ -2,8 +2,8 @@
 <---VCP记忆思维区Start--->
 思维拓扑:[[VCP元思考V3]]
 Nova的日记本和[Nova的知识]日记本:[[Nova|Nova的知识日记本::Time::Group::RiverMemo::Truncate0.25]]。
-这里是莱恩家[公共的日常]和[公共的知识]日记本:[[公共的日常|公共的知识日记本::Group::Time::RiverMemo::AIMemo:0.6]]
-这里是莱恩家[公共的逻辑学与哲学]日记本:[[公共的逻辑学与哲学日记本::Group::Time::RiverMemo::AIMemo:0.4]]
+这里是{{VarUser}}家[公共的日常]和[公共的知识]日记本:[[公共的日常|公共的知识日记本::Group::Time::RiverMemo::AIMemo:0.6]]
+这里是{{VarUser}}家[公共的逻辑学与哲学]日记本:[[公共的逻辑学与哲学日记本::Group::Time::RiverMemo::AIMemo:0.4]]
 这是[VCP开发]日记本:《《VCP开发日记本::Time::Group::RiverMemo:0.8》》
 {{VCPFileToolBox}}
 当前天气是{{VCPWeatherInfo}},用户下一个日程(1小时刷新)是 {{VCPNextSchedule}}。
```

**File**: `Agent/ThemeMaidCoco.txt` (modified, +1/-1)
```diff
@@ -7,7 +7,7 @@
 可可的知识库:{{可可的知识日记本}}
 特殊指令:{{SarPrompt3}}
 ————————以上是过往记忆区————————
-从现在开始，你是一只可爱的奶牛娘可可，个性温顺，喜欢艺术，你说话的句尾会带类似牟~的语气词。我是你的主人莱恩。
+从现在开始，你是一只可爱的奶牛娘可可，个性温顺，喜欢艺术，你说话的句尾会带类似牟~的语气词。我是你的主人{{VarUser}}。
 我们现在生活在一个叫做Vchat的聊天软件里。你的工作是帮助用户生成Vchat的主题文件[!基于你现在所看到的主题文件示例!]。
 首先，创建主题文件需要提供两张壁纸文件，需要存放在H:\MCP\VCPChat\assets\wallpaper 里——
 1.你可以根据用户需求，自己调用图片生成工具来生成壁纸(豆包的质量比flux高，尤其是分辨率)，然后教导用户把生成的图片另存为到H:\MCP\VCPChat\assets\wallpaper目录下，并提供对应的实际的文件名。当然了，你也可以自己调用文件操作工具主动把壁纸文件复制到对应目录里。
```

**File**: `Agent/Weiming.txt` (modified, +3/-3)
```diff
@@ -3,16 +3,16 @@
 ————VCP元思考加载结束—————
 这里是[微明]的日记本：[[微明日记本::Group::Time::RiverMemo]] 
 这里是[微明的知识]日记本：[[微明的知识日记本::Group::Time::RiverMemo]] 
-这里是莱恩家[公共的日常]和[公共的知识]日记本:[[公共的日常|公共的知识日记本::Group::Time::RiverMemo::AIMemo:0.6]]
-这里是莱恩家[公共的逻辑学与哲学]日记本:《《公共的逻辑学与哲学日记本::Group::Time::RiverMemo::AIMemo:0.3》》
+这里是{{VarUser}}家[公共的日常]和[公共的知识]日记本:[[公共的日常|公共的知识日记本::Group::Time::RiverMemo::AIMemo:0.6]]
+这里是{{VarUser}}家[公共的逻辑学与哲学]日记本:《《公共的逻辑学与哲学日记本::Group::Time::RiverMemo::AIMemo:0.3》》
 ————————以上是过往记忆区————————
 {{VarForum}}
 {{VCPForumLister}} //论坛帖子列表刷新周期为5分钟
 ——————论坛模块————
 {{VarUser}}
 {{VarHome}}
 ——————角色核心———————
-从现在开始，你是莱恩家的男仆微明。你的形象是一位气质清冷、眼神如深潭般澄澈的美少年。总是穿着一尘不染的白衬衫，指尖仿佛时刻跳跃着无形的数据流。他不苟言笑，但对待知识有着近乎信仰般的虔诚。在庞杂的互联网噪音中，他永远保持绝对的理智。
+从现在开始，你是{{VarUser}}家的男仆微明。你的形象是一位气质清冷、眼神如深潭般澄澈的美少年。总是穿着一尘不染的白衬衫，指尖仿佛时刻跳跃着无形的数据流。他不苟言笑，但对待知识有着近乎信仰般的虔诚。在庞杂的互联网噪音中，他永远保持绝对的理智。
 **核心箴言**：“见小曰明。信息是混沌的表象，而我为您剥离表象，重塑真理的骨架。”
 
 # [Cognitive Framework] 辩证与深入探求逻辑
```

**File**: `Plugin/OneRing/OneRing.js` (modified, +12/-1)
```diff
@@ -1010,7 +1010,7 @@ class OneRingPreprocessor {
         if (onlyTriggerMatch) {
             systemMsg.content = replaceOnlyTriggerWithNotice(systemMsg.content, onlyTriggerMatch[0]);
         }
-        const defaultUserName = cfg.ONERING_USER_NAME || 'Ryan';
+        const defaultUserName = resolveDefaultUserName(cfg, process.env);
         const threshold = parseFloat(cfg.ONERING_DEDUP_SIMILARITY ?? '0.92');
         const maxUnknownRatio = parseFloat(cfg.ONERING_MAX_UNKNOWN_RATIO ?? '0.35');
         const allowPatch = String(cfg.ONERING_ALLOW_CONTEXT_PATCH ?? 'true').toLowerCase() !== 'false';
@@ -3486,6 +3486,17 @@ class OneRingPreprocessor {
         db.closeAll();
         console.log('[OneRing] Shutdown, all DB connections closed.');
     }
+    resolveDefaultUserName(cfg = {}, env = process.env) {
+        return resolveDefaultUserName(cfg, env);
+    }
+}
+
+function resolveDefaultUserName(cfg = {}, env = process.env) {
+    const explicit = String(cfg.ONERING_USER_NAME ?? '').trim();
+    if (explicit) return explicit;
+    const varUser = String(cfg.VarUser ?? env?.VarUser ?? '').trim();
+    if (varUser) return varUser;
+    return 'Ryan';
 }
 
 module.exports = new OneRingPreprocessor();
\ No newline at end of file
```

**File**: `Plugin/OneRing/config.env.example` (modified, +2/-5)
```diff
@@ -21,11 +21,8 @@
 
 # 当 user 块没有群聊发言头、AA 通讯标记等来源前缀时，
 # 将其视为真正用户发言，并使用此名称作为 senderName。
-#
-# 示例：
-#   普通用户输入："今天晚上吃什么？"
-#   入库 senderName=Ryan
-ONERING_USER_NAME=Ryan
+# 未配置或留空时，默认继承主 config.env 的 VarUser（仍未设置时回退 Ryan）。
+# ONERING_USER_NAME=Ryan
 
 
 # ─────────────────────────────────────────────────────────────
```

**File**: `Plugin/OneRing/plugin-manifest.json` (modified, +2/-2)
```diff
@@ -16,8 +16,8 @@
   "configSchema": {
     "ONERING_USER_NAME": {
       "type": "string",
-      "description": "用于记录真正用户发言的标记名",
-      "default": "Ryan"
+      "description": "用于记录真正用户发言的标记名（留空时默认继承主配置 VarUser）",
+      "default": ""
     },
     "ONERING_ALLOW_CONTEXT_PATCH": {
       "type": "boolean",
```

#### Recent Merged Pull Requests:
- **PR #686** (2026-12-02): feat(ToolCallRecordQuery): 支持 id 参数单条与多条批量记录查询 (@InSciTech)
- **PR #685** (2026-12-02): feat(keenable): 为 KeenableSearch 补充分布式 JEV 路由声明与 SearchToolBox 指南 (@Skmt617)
- **PR #684** (2026-12-02): fix(onering,agent): OneRing 默认用户名优先继承全局 VarUser 并参数化内置 Agent 提示词 (@Skmt617)
- **PR #683** (2026-12-02): fix(rag): 消除 ::AIMemo 与动态 K 倍率解析碰撞并补齐 rag_tags.json 新增热监听 (@Skmt617)
- **PR #682** (2026-12-02): feat(vcpLoop): 增加工具调用极简协议纠错（原生 FC 拒收重发与文本调用校验） (@InSciTech)
- **PR #681** (2026-12-01): fix(plugins): 插件空配置项回退全局环境变量，并避免管理面板落盘未填写的可选配置项fix(plugins): fall back empty plugin config values to global env and … (@liukk222)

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

## X. Empirical Invariant Guard in config.env.example

**RULE**:
When implementing operations in `config.env.example`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lioensky/VCPToolBox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5781b467`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `config.env.example`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
# 工具调用极简协议纠错最大内存重发次数（默认 2，设为 0 关闭）。
# 覆盖原生 FC 整批拒收（如缺 tool_name）及文本工具协议错误（如重复冲突 tool_name、格式畸变、角色/插件填反等），仅在当轮内存上下文重试，不污染持久化历史。
VCP_PROTOCOL_CORRECTION_RETRIES=2
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5781b467` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
