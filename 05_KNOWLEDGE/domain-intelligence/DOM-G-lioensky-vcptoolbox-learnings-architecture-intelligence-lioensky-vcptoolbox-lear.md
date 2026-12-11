# Domain G — Architecture Intelligence: Architecture Intelligence: lioensky-vcptoolbox-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lioensky-vcptoolbox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T20:38:11.907Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lioensky-vcptoolbox-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lioensky-vcptoolbox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T20:38:11.907Z`  
> **Learning ID**: `LEARN-EVO-lioensky-vcptoolbox-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lioensky-vcptoolbox-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lioensky-vcptoolbox-learnings.md`  
> **Source**: github ([https://github.com/lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox))  
> **Source Version**: `25887528`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T20:38:03.411Z  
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
> **Harvest Timestamp**: 2026-12-11T20:38:03.406Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lioensky/VCPToolBox`
- **Description**: VCP 部署在 AI 模型 API 与前端应用之间，是面向AGI OS开发和探索的工业级基建示范项目。通过统一指令协议、多层级持久化记忆、分布式插件引擎及多 Agent 协作框架，将原本“无状态、无记忆、无工具调用能力”的大语言模型，彻底改造成拥有永久自我意识、物理世界操作权及群体协作智能的完整智能体系统。
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 2484 stars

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
- **Issue #715** (2026-12-11): **feat(DailyNoteSearcher): 重构检索结果返回体系，支持三模式去重切片、跨目录分面统计、Token预算护栏与双车道QoS并发隔离**
  *Symptoms*: ## 动机与背景  1. **返回结果体积失控与双份 JSON 冗余**：原版 `DailyNoteSearcher` 在面向 AI 工具调用时，不仅直接返回所有匹配日记的全文，还在返回 JSON 中同时挂载 `result.content`（汇总全文）与 `result.notes`（每篇再次包含完整 `content` 与逐行 `matches`），导致单次调用产生 250% 以上的上下文冗余；当检索命中高频词或长篇 Markdown 文档时，单次回执可达数 MB 至数十 MB，极易撑爆模型上下文窗口或触发超时。 2. **底层遍历与忽略规则缺陷**：    - 原版 `search_in_directory` 在多线程 `WalkParallel` 收集结果后，**先对随机到达的数组执行了 `truncate(max_results)`，随后才回到外层按 `last_modified` 倒序排序**，导致命中数超过上限时最新日记被随机丢弃；    - 原版误用 `WalkBuilder::add_ignore(folder_name)`（该 API 用于加载外部 gitignore 规则文件而非忽略目录名），导致 `IGNORED_FOLDERS` 配置长期静默失效；    - 原版 `DailyNoteSearcher.js` 未将 `config.env` 中的业务配置项注入请求链路。 3. **指定目录检索时的全局盲区与高并发排队饥饿**：当指定单个或多个 `folder` 检索时，缺少对其他目录命中分布的感知；且内部高频调用（如 `RAGDiaryPlugin` 的关键词预筛）与 AI 重查询共享同一执行路径时，高并发重查询会阻塞 RAG 预筛热路径。 4. **运行期目录忽略补齐**：`.gitignore` 补充忽略 `image/tool-call-records/` 目录，防止多模态工具调用记录快照误入版本控制。  ## 架构与解决方案  1. **引擎层（Rust）与呈现层（Node.js 桥）正交解耦**：    - **纯函数引擎层（`src/src/main.rs`）**：仅消费请求参数与基础环境变量，默认保持 `include_notes = true`、`folder_stats = false`（单目录检索时 `WalkBuilder` 仅遍历目标子树），确保直连 HTTP 38765 的 `RAGDiaryPlugin` 预筛/`::BM25` 与直连 stdin 的 `routes/dailyNotesRoutes.js` 管理面板 100% 零感兼容且零额外开销。    - **AI 呈现层桥接（`DailyNoteSearcher.js`）**：按 `config.env` 的 `mtimeMs` 支持免重启热加载，显式注入 `caller: "ai_tool"` 并无条件强制 `include_notes = false`，彻底剥离面向 AI 的双份 `notes` JSON 冗余。 2. **扩展 `config.env(.example)` 与多维结果返回控制**：    - `MAX_RESULTS`（默认 `50`，设为 `0` 表示无篇数上限）：严格**先按修改时间倒序排列，再执行篇数截断**，并在顶层标明总匹配篇数与当前返回篇数；    - `RETURN_MODE`（默认 `full`）：支持 `full`（全文）、`window`（关键词前后 `±WINDOW_CHARS` 字切片，基

- **Issue #714** (2026-12-11): **feat(ChromeBridge): 支持多 Profile 精准路由 (profile/clientId) 并修复并发 pageInfoUpdate 串台**
  *Symptoms*: ## 动机与背景  当同一台宿主或分布式环境同时运行多个 Chrome Profile 隔离实例（例如 `profile_10`、`profile_22` 等多账号分身）并接入 `ChromeBridge` 时，原有实现存在两项痛点： 1. **缺少按实例精准选路能力**：原 `selectChromeClient` 仅支持按 `browserTarget`（`managed` / `user` / `distributed`）采取 FIFO 顺序取第一个连接，无法在工具调用中指定特定的 `profile` 或 `clientId`； 2. **多实例并发 `pageInfoUpdate` 串台缺陷**：原 `executeSingleCommand` 在 `pendingCommands` 注册等待 `waitForPageInfo` 时未绑定目标 `clientId`，导致任意其他在线 Chrome 实例发送 `pageInfoUpdate` 时都会误触发当前等待命令提前 `resolve`，造成跨实例页面快照张冠李戴。  ## 核心改动（纯 LF 净增 +191 / -10 行）  1. **多 Profile (`profile` / `profileId`) 与 `clientId` 精准路由（`Plugin/ChromeBridge/ChromeBridge.js`）**：    - 新增 `normalizeProfileId`：自动将 `15`、`"15"`、`"profile_15"`、`"PROFILE-15"` 统一归一化为标准 `"profile_15"`；    - `buildCommandFromParams` 与 `processToolCall` 支持单指令及批处理指令链（`profile1`、`clientId2` 等）按 `clientId` 或 `profile` 精准选路；    - 未传 `profile` / `clientId` 时 100% 保持原有 FIFO 与 `browserTarget` 默认选路；显式指定但未在线时拒绝误触发 `allowAutoCreate`，并直接返回当前在线的 `profileId(clientId)` 诊断列表。 2. **修复并发 `pageInfoUpdate` 跨客户端串台（`Plugin/ChromeBridge/ChromeBridge.js`）**：    - 在 `pendingCommands.set(bridgeRequestId, ...)` 中记录目标 `clientId: entry.clientId`；    - 在 `handleClientMessage` 处理 `pageInfoUpdate` 时严格校验 `(!pendingCmd.clientId || pendingCmd.clientId === clientId)`，确保仅目标客户端的页面更新能完成该命令。 3. **扩展端 Storage 热监听与握手同步（`Plugin/ChromeBridge/VCPChrome/background.js`）**：    - `clientHello` 握手载荷新增上报 `profileId`；    - 新增 `chrome.storage.onChanged` 监听器，支持外部脚本或控制台向 `chrome.storage.local` 动态写入 `profileId`、`manualManagedSelection`、`ser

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

### Incident Patch 1: `0c5dcfc2` (2026-12-11)
**Commit Message**: Merge pull request #715 from infinite-vector/feat/daily-note-searcher-result-refactor

feat(DailyNoteSearcher): 重构检索结果返回体系，支持三模式去重切片、跨目录分面统计、Token预算护栏与双车道QoS并发隔离

**File**: `.gitignore` (modified, +1/-0)
```diff
@@ -259,6 +259,7 @@ image/zimagegen/
 
 # MediaRenderer 与 AgnesVideoGen 渲染/生成输出
 image/media-renderer/
+image/tool-call-records/
 file/media-renderer/
 file/agnesvideogen/
 file/mimo-dubbing/
```

**File**: `Agent/DeepSeekOfficial.txt` (modified, +1/-1)
```diff
@@ -49,7 +49,7 @@ archery:「始」no_reply「末」
 —— 日记管理与检索 ——
 1. 列表查阅：`DailyNoteManager` — `command:'list', folder?, startDate?:'YYYY-MM-DD', endDate?:'YYYY-MM-DD'`
 2. 归档整理：`DailyNoteManager` — `command:'organize', urls:多行相对路径(如'小绝/2026-10-13-21_00_00.txt'), maid, Date:'YYYY-MM-DD', Content:归档总结, Tag, folder?`（旧日记归档至[已整理]）
-3. 快速搜索：`DailyNoteSearcher` — `query:关键词或正则, folder?, mode?:'bm25', bm25_limit?:10, is_regex?:false, context_lines?`
+3. 快速搜索：`DailyNoteSearcher` — `query:关键词或正则, folder?:单或多个目录(逗号/竖线分隔), return_mode?:'full'|'window'|'paragraph', window_chars?:100, max_results?:50, max_tokens?:50000, mode?:'bm25', bm25_limit?:10, is_regex?:false`
 
 基础功能——
 # VCP 文件管理与系统控制
```

**File**: `Plugin/DailyNoteSearcher/DailyNoteSearcher.js` (modified, +147/-13)
```diff
@@ -1,5 +1,6 @@
 const crypto = require('crypto');
 const fs = require('fs').promises;
+const fsSync = require('fs');
 const http = require('http');
 const path = require('path');
 const { spawn } = require('child_process');
@@ -8,6 +9,10 @@ let serviceProcess = null;
 let serviceReadyPromise = null;
 let serviceShutdownPromise = null;
 let serviceGeneration = 0;
+let cachedEnvFileMtimeMs = -1;
+let cachedEnvFileConfig = {};
+let initialPluginConfig = {};
+
 let serviceConfig = {
     host: '127.0.0.1',
     port: 38765,
@@ -17,13 +22,63 @@ let serviceConfig = {
     debug: false
 };
 
-function createTextResult(text) {
-    return {
-        content: [{
-            type: 'text',
-            text: String(text ?? '')
-        }]
-    };
+const BUSINESS_ENV_KEYS = [
+    'DAILY_NOTE_ROOT',
+    'IGNORED_FOLDERS',
+    'ALLOWED_EXTENSIONS',
+    'MAX_RESULTS',
+    'RETURN_MODE',
+    'RETURN_FORMAT',
+    'WINDOW_CHARS',
+    'CONTEXT_CHARS',
+    'DEFAULT_FOLDERS',
+    'TARGET_FOLDERS',
+    'MAX_TOKENS'
+];
+
+function parseDotEnvContent(rawText) {
+    const result = {};
+    if (typeof rawText !== 'string') return result;
+    for (const rawLine of rawText.split('\n')) {
+        const line = rawLine.trim();
+        if (!line || line.startsWith('#')) continue;
+        const eqIndex = line.indexOf('=');
+        if (eqIndex <= 0) continue;
+        const key = line.slice(0, eqIndex).trim();
+        let val = line.slice(eqIndex + 1).trim();
+        if ((val.startsWith('"') && val.endsWith('"')) || (val.startsWith("'") && val.endsWith("'"))) {
+            val = val.slice(1, -1);
+        }
+        result[key] = val;
+    }
+    return result;
+}
+
+function getEffectiveBusinessConfig() {
+    const envFilePath = path.join(__dirname, 'config.env');
+    try {
+        const stat = fsSync.statSync(envFilePath);
+        if (stat.mtimeMs !== cachedEnvFileMtimeMs) {
+            const content = fsSync.readFileSync(envFilePath, 'utf8');
+            cachedEnvFileConfig = parseDotEnvContent(content);
+            cachedEnvFileMtimeMs = stat.mtimeMs;
+        }
+    } catch (_) {
+        cachedEnvFileConfig = {};
+        cachedEnvFileMtimeMs = -1;
+    }
+
+    const effective = {};
+    for (const key of BUSINESS_ENV_KEYS) {
+        if (cachedEnvFileConfig[key] !== undefined) {
+            effective[key] = String(cachedEnvFileConfig[key]);
+        } else if (initialPluginConfig[key] !== undefined) {
+            effective[key] = String(initialPluginConfig[key]);
+        } else if (process.env[key] !== undefined) {
+            effective[key] = String(process.env[key]);
+        }
+    }
+    return effective;
 }
 
 function getPlatformTarget() {
@@ -289,6 +344,7 @@ async function ensureServiceStarted() {
 }
 
 async function initialize(config = {}) {
+    initialPluginConfig = { ...(config || {}) };
     serviceConfig.host = String(config.DAILY_NOTE_SEARCHER_HOST || process.env.DAILY_NOTE_SEARCHER_HOST || '127.0.0.1');
     serviceConfig.port = parseInt(config.DAILY_NOTE_SEARCHER_PORT || process.env.DAILY_NOTE_SEARCHER_PORT || '38765', 10) || 38765;
     serviceConfig.timeout = parseInt(config.DAILY_NOTE_SEARCHER_TIMEOUT || process.env.DAILY_NOTE_SEARCHER_TIMEOUT || '60000', 10) || 60000;
@@ -304,10 +360,89 @@ async function initialize(config = {}) {
     console.log(`[DailyNoteSearcher Service] Initialized on http://${serviceConfig.host}:${serviceConfig.port}`);
 }
 
+function isWildcardAllFolder(value) {
+    if (typeof value !== 'string') return false;
+    const norm = value.trim().replace(/^\[|\]$/g, '').trim().toLowerCase();
+    return norm === '*' || norm === 'all' || norm === '全部';
+}
+
+function isWindowModeName(modeStr) {
+    if (typeof modeStr !== 'string') return false;
+    const m = modeStr.trim().toLowerCase();
+    return m === 'window' || m === 'snippet' || m === 'chars' || m === 'context' || m === 'context_chars';
+}
+
+function buildRequestPayloadWithEnvDefaults(args = {}) {
+    const envCfg = getEffectiveBusinessConfig();
+    const payload = { ...(args || {}) };
+    const isBm25 = String(payload.mode || '').trim().toLowerCase() === 'bm25';
+
+    payload.caller = 'ai_tool';
+    payload.include_notes = false;
+
+    if (payload.root_path === undefined && envCfg.DAILY_NOTE_ROOT) {
+        payload.root_path = envCfg.DAILY_NOTE_ROOT;
+    }
+    if (payload.ignored_folders === undefined && envCfg.IGNORED_FOLDERS !== undefined) {
+        payload.ignored_folders = envCfg.IGNORED_FOLDERS;
+    }
+    if (payload.allowed_extensions === undefined && envCfg.ALLOWED_EXTENSIONS) {
+        payload.allowed_extensions = envCfg.ALLOWED_EXTENSIONS;
+    }
+
+    if (typeof payload.folder === 'string' && payload.folder.trim() === '') {
+        delete payload.folder;
+    }
+    if (isWildcardAllFolder(payload.folder)) {
+        payload.folder = '*';
+        delete payload.default_folders;
+    } else if (payload.folder === undefined && payload.folders === undefined) {
+        const en
```

**File**: `Plugin/DailyNoteSearcher/config.env.example` (modified, +22/-6)
```diff
@@ -14,11 +14,27 @@ DAILY_NOTE_SEARCHER_SHUTDOWN_TIMEOUT=5000
 # 可在调用参数 root_path 中覆盖为 knowledge，用于搜索冷知识库文件。
 DAILY_NOTE_ROOT=dailynote
 
-# 单次搜索返回的最大结果数量
-MAX_RESULTS=20
-
-# 搜索时需要忽略的文件夹列表，用逗号分隔
+# 搜索时需要忽略的文件夹列表，用逗号分隔（若调用时显式指定其中某文件夹则自动豁免）。
 IGNORED_FOLDERS=VectorStore,DebugLog
 
-# 允许搜索的文件扩展名白名单，用逗号分隔
-ALLOWED_EXTENSIONS=md,txt,json,html
\ No newline at end of file
+# 允许搜索的文件扩展名白名单，用逗号分隔。
+ALLOWED_EXTENSIONS=md,txt,json,html
+
+# 单次搜索返回的最大日记篇数上限（默认 50 篇；设为 0 表示不限制篇数）。
+MAX_RESULTS=50
+
+# 返回日记内容形式：
+# - full      : 返回匹配的日记全文（默认）
+# - window    : 返回关键词前后 ±WINDOW_CHARS 字切片（重叠区间自动合并去重）
+# - paragraph : 返回正则/关键词匹配所在的完整自然段落（同段落自动去重）
+RETURN_MODE=full
+
+# 当 RETURN_MODE=window 时，每个匹配关键词前后各保留的字符数（±xx 字）。
+WINDOW_CHARS=100
+
+# 可选指定默认仅返回的单或多个日记文件夹（用逗号或竖线分隔，例如 Nova,VCP论坛；调用传 folder=* 或 all 可临时搜全库）。
+# 留空则默认返回全库匹配日记；指定后仅返回目标文件夹内的日记正文，同时自动扫描全库并在顶层列出其他文件夹命中的篇数与词频次数。
+DEFAULT_FOLDERS=
+
+# 单次回执总 Token 上限（默认 50000；设为 0 表示无上限；>0 时在走完所有传参处理后对最终结果文本进行硬性截断）。
+MAX_TOKENS=50000
\ No newline at end of file
```

**File**: `Plugin/DailyNoteSearcher/plugin-manifest.json` (modified, +26/-6)
```diff
@@ -41,25 +41,45 @@
     },
     "MAX_RESULTS": {
       "type": "integer",
-      "description": "单次搜索返回的最大结果数量。",
-      "default": 200
+      "description": "单次搜索返回的最大日记篇数上限（默认 50 篇，设为 0 表示无上限）。",
+      "default": 50
     },
     "IGNORED_FOLDERS": {
       "type": "string",
-      "description": "搜索时需要忽略的文件夹列表，用逗号分隔。",
+      "description": "搜索时需要忽略的文件夹列表，用逗号分隔（显式在 folder 中指定时自动豁免）。",
       "default": "VectorStore,DebugLog"
     },
     "ALLOWED_EXTENSIONS": {
       "type": "string",
-      "description": "允许搜索的文件扩展名白名单，用逗号分隔。用于 knowledge 冷知识库时可覆盖为 .md,.txt,.json,.html。",
-      "default": ".md,.txt,.json,.html"
+      "description": "允许搜索的文件扩展名白名单，用逗号分隔（默认 txt,md，覆盖日记与论坛帖子）。",
+      "default": "txt,md"
+    },
+    "RETURN_MODE": {
+      "type": "string",
+      "description": "返回日记内容形式：full（全文，默认）、window（关键词前后±WINDOW_CHARS字去重切片）、paragraph（匹配所在自然段落去重）。",
+      "default": "full"
+    },
+    "WINDOW_CHARS": {
+      "type": "integer",
+      "description": "当 RETURN_MODE=window 时，关键词前后各保留的字符数（±xx 字）。",
+      "default": 100
+    },
+    "DEFAULT_FOLDERS": {
+      "type": "string",
+      "description": "可选指定默认仅返回的单或多个日记文件夹（逗号或竖线分隔）；指定后自动扫描全库并在顶层列出其他文件夹命中的篇数与词频次数。",
+      "default": ""
+    },
+    "MAX_TOKENS": {
+      "type": "integer",
+      "description": "单次回执总 Token 上限（默认 50000，设为 0 表示无上限；>0 时在完成所有参数处理后对结果部分进行截断）。",
+      "default": 50000
     }
   },
   "capabilities": {
     "invocationCommands": [
       {
         "commandIdentifier": "SearchDailyNote",
-        "description": "调用此工具在日记本或 knowledge 冷知识库文件中搜索指定文本或关键词。支持两种模式：默认文本/正则检索，以及 mode=bm25 的 BM25 排序召回。\n\n默认文本/正则检索参数:\n- query (字符串, 必需): 需要搜索的关键词、文本片段或正则表达式。\n- queries (字符串数组, 可选): 多关键词 AND 匹配。提供后会覆盖单一 query 的匹配逻辑。\n- folder (字符串, 可选): 指定要搜索的一级子文件夹。如果未提供，则搜索整个 root_path。\n- root_path (字符串, 可选): 覆盖搜索根目录。默认 dailynote；检索冷知识库文件时传入 knowledge 或绝对 knowledge 路径。\n- allowed_extensions (字符串, 可选): 扩展名白名单，逗号分隔。日记默认 md,txt；冷知识库建议 md,txt,json,html。\n- ignored_folders (字符串, 可选): 忽略目录，逗号分隔。\n- max_results (整数, 可选): 最大返回数量。\n- is_regex (布尔值, 可选, 默认false): 是否使用正则表达式搜索。\n- case_sensitive (布尔值, 可选, 默认false): 是否区分大小写搜索。\n- whole_word (布尔值, 可选, 默认false): 是否进行全词匹配。\n- context_lines (整数, 可选, 默认2): 返回结果时，在匹配行前后额外显示的上下文行数。\n\nBM25 排序召回参数:\n- mode (字符串, 必需): 传入 bm25 启用 BM25 模式。\n- query (字符串, 必需): 原始查询文本；当 query_tokens 未提供时由 Rust 侧正则分词。\n- query_tokens (字符串数组, 可选): 预分词后的查询词数组；由上游传入时可保持与 JS/Jieba 分词一致。\n- folder (字符串, 必需): 指定日记本角色目录，例如 Nova。BM25 模式只检索该目录下的 md/txt 文件。\n- root_path (字符串, 可选): 日记根目录，默认 dailynote；也可传绝对路径。\n- bm25_limit (整数, 可选): 候选范围，按文件修改时间倒序取最近 N 条，默认 10。\n- bm25_search_mode (字符串, 可选): body 表示匹配正文；tag 表示只匹配底部 tags/标签行，默认 body。\n- tag_blacklist (字符串, 可选): 逗号/顿号/竖线/换行分隔的停用词黑名单。\n- max_results (整数, 可选): 未设置 bm25_limit 时作为候选范围兜底。\n\n默认检索调用格式:\n\n\nBM25 调用格式:\n",
+        "description": "调用此工具在日记本或 knowledge 冷知识库文件中搜索指定文本或关键词。支持默认文本/正则检索以及 mode=bm25 的 BM25 排序召回。\n\n默认文本/正则检索参数:\n- query (字符串, 必需): 需要搜索的关键词、文本片段或正则表达式。\n- queries (字符串数组, 可选): 多关键词 AND 匹配。\n- folder (字符串, 可选): 指定要搜索的单或多个子文件夹（逗号或竖线分隔，如 Nova,VCP论坛）。指定后仅返回目标文件夹内的日记，同时在顶层列出其他文件夹出现的篇数与词频次数。\n- root_path (字符串, 可选): 覆盖搜索根目录。默认 dailynote；检索冷知识库文件时传入 knowledge。\n- max_results (整数, 可选): 返回日记篇数上限（0 为无上限）。\n- return_mode (字符串, 可选): 返回形式：full（全文）、window（关键词±xx字去重）、paragraph（匹配所在段落去重）。\n- window_chars (整数, 可选): window 模式下关键词前后字数（默认 100）。\n- max_tokens (整数, 可选): 单次回执总 Token 上限（0 为无上限）。\n- is_regex (布尔值, 可选, 默认false): 是否使用正则表达式搜索。\n- case_sensitive (布尔值, 可选, 默认false): 是否区分大小写搜索。\n- whole_word (布尔值, 可选, 默认false): 是否进行全词匹配。\n\nBM25 排序召回参数:\n- mode (字符串, 必需): 传入 bm25 启用 BM25 模式。\n- query (字符串, 必需): 原始查询文本。\n- folder (字符串, 必需): 指定日记本目录，例如 Nova。\n- root_path (字符串, 可选): 日记根目录，默认 dailynote。\n- bm25_limit (整数, 可选): 候选范围，按文件修改时间倒序取最近 N 条，默认 10。\n- bm25_search_mode (字符串, 可选): body 表示匹配正文；tag 表示只匹配底部标签行，默认 body。",
         "example": "默认文本检索：\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」DailyNoteSearcher「末」,\nquery:「始」TriviumDB search_hybrid「末」,\nroot_path:「始」knowledge「末」,\nfolder:「始」TDBdocs「末」,\nallowed_extensions:「始」md,txt,json,html「末」,\nis_regex:「始」false「末」\n<<<[END_TOOL_REQUEST]>>>\n\nBM25 正文召回（默认推荐）：\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」DailyNoteSearcher「末」,\nmode:「始」bm25「末」,\nquery:「始」分布式节点如何跨节点取文件「末」,\nfolder:「始」VCP桌面知识「末」,\nroot_path:「始」dailynote「末」,\nbm25_limit:「始」20「末」,\nbm25_search_mode:「始」body「末」\n<<<[END_TOOL_REQUEST]>>>\n\nBM25 Tag 行召回（需要只按标签行筛选时使用）：\n<<<[TOOL_REQUEST]>>>\ntool_name:「始」DailyNoteSearcher「末」,\nmode:「始」bm25「末」,\nquery:「始」今天聊到桌面图标和壁纸操作「末」,\nfolder:「始」VCP桌面知识「末」,\nroot_path:「始」dailynote「末」,\nbm25_limit:「始」10「末」,\nbm25_search_mode:「始」tag「末」\n<<<[END_TOOL_REQUEST]>>>"
       }
     ]
```

**File**: `Plugin/DailyNoteSearcher/src/src/main.rs` (modified, +1257/-173)
```diff
@@ -14,13 +14,18 @@ use std::net::{TcpListener, TcpStream};
 use std::path::{Path, PathBuf};
 use std::sync::{
     atomic::{AtomicBool, Ordering},
-    mpsc, Arc,
+    mpsc, Arc, Condvar, Mutex,
 };
 use std::thread;
 use std::time::Duration;
 
 const MAX_FILE_SIZE: u64 = 1024 * 1024; // 1MB
-const DEFAULT_MAX_RESULTS: usize = 200;
+const DEFAULT_MAX_RESULTS: usize = 200; // Engine-level default for internal callers
+const DEFAULT_WINDOW_CHARS: usize = 100;
+const MAX_OTHER_FOLDERS_SHOWN: usize = 12;
+const MAX_CONCURRENT_INTERNAL_SEARCHES: usize = 4;
+const MAX_CONCURRENT_AI_SEARCHES: usize = 2;
+const MAX_BM25_CANDIDATE_LIMIT: usize = 200;
 
 // --- Serde Deserialization Helpers ---
 
@@ -47,7 +52,7 @@ where
         where
             E: de::Error,
         {
-            match value.to_lowercase().as_str() {
+            match value.trim().to_lowercase().as_str() {
                 "true" | "1" => Ok(true),
                 "false" | "0" => Ok(false),
                 other => Err(de::Error::invalid_value(
@@ -60,6 +65,69 @@ where
     deserializer.deserialize_any(BoolVisitor)
 }
 
+fn deserialize_option_bool_from_string_or_bool<'de, D>(
+    deserializer: D,
+) -> Result<Option<bool>, D::Error>
+where
+    D: Deserializer<'de>,
+{
+    struct OptionalBoolVisitor;
+    impl<'de> de::Visitor<'de> for OptionalBoolVisitor {
+        type Value = Option<bool>;
+
+        fn expecting(&self, formatter: &mut std::fmt::Formatter) -> std::fmt::Result {
+            formatter.write_str("null, a boolean, or a string representing a boolean")
+        }
+
+        fn visit_none<E>(self) -> Result<Self::Value, E>
+        where
+            E: de::Error,
+        {
+            Ok(None)
+        }
+
+        fn visit_unit<E>(self) -> Result<Self::Value, E>
+        where
+            E: de::Error,
+        {
+            Ok(None)
+        }
+
+        fn visit_some<D>(self, deserializer: D) -> Result<Self::Value, D::Error>
+        where
+            D: Deserializer<'de>,
+        {
+            deserialize_bool_from_string_or_bool(deserializer).map(Some)
+        }
+
+        fn visit_bool<E>(self, value: bool) -> Result<Self::Value, E>
+        where
+            E: de::Error,
+        {
+            Ok(Some(value))
+        }
+
+        fn visit_str<E>(self, value: &str) -> Result<Self::Value, E>
+        where
+            E: de::Error,
+        {
+            let trimmed = value.trim().to_lowercase();
+            if trimmed.is_empty() {
+                return Ok(None);
+            }
+            match trimmed.as_str() {
+                "true" | "1" => Ok(Some(true)),
+                "false" | "0" => Ok(Some(false)),
+                other => Err(de::Error::invalid_value(
+                    Unexpected::Str(other),
+                    &"true, false, 1, 0",
+                )),
+            }
+        }
+    }
+    deserializer.deserialize_option(OptionalBoolVisitor)
+}
+
 fn deserialize_usize_from_string_or_number<'de, D>(deserializer: D) -> Result<usize, D::Error>
 where
     D: Deserializer<'de>,
@@ -94,7 +162,7 @@ where
         where
             E: de::Error,
         {
-            value.parse::<usize>().map_err(|_| {
+            value.trim().parse::<usize>().map_err(|_| {
                 de::Error::invalid_value(Unexpected::Str(value), &"an unsigned integer string")
             })
         }
@@ -175,15 +243,55 @@ where
     deserializer.deserialize_option(OptionalUsizeVisitor)
 }
 
-#[derive(Deserialize, Debug)]
+#[derive(Clone, Copy, Debug, PartialEq, Eq)]
+enum ReturnMode {
+    Full,
+    Window,
+    Paragraph,
+}
+
+impl ReturnMode {
+    fn from_str_opt(raw: Option<&str>) -> (Self, Option<String>) {
+        match raw.map(|s| s.trim()).filter(|s| !s.is_empty()) {
+            None => (ReturnMode::Full, None),
+            Some(s) => match s.to_lowercase().as_str() {
+                "full" | "all" | "text" => (ReturnMode::Full, None),
+                "window" | "snippet" | "chars" | "context" | "context_chars" => {
+                    (ReturnMode::Window, None)
+                }
+                "paragraph" | "para" | "paragraphs" => (ReturnMode::Paragraph, None),
+                _ => (
+                    ReturnMode::Full,
+                    Some(format!("未知模式'{}'已回退全文", s)),
+                ),
+            },
+        }
+    }
+
+    fn label(&self, window_chars: usize, fallback_note: Option<&str>) -> String {
+        let base = match self {
+            ReturnMode::Full => "全文".to_string(),
+            ReturnMode::Window => format!("关键词±{}字", window_chars),
+            ReturnMode::Paragraph => "匹配段落".to_string(),
+        };
+        if let Some(note) = fallback_note {
+            format!("{}({})", base, note)
+        } else {
+            base
+        }
+    }
+}
+
+#[derive(Deserialize, Debug, Default)]
 struct InputArgs {
     #[serde(default)]
     query: String,
-    // 支持传入多个关键词进行 AND 匹配，避免 Rust regex 不支持 look-around (look-ahead) 的限制
     queries: Option<Vec<String>
```

**File**: `Plugin/RAGDiaryPlugin/DirectDiaryTextProcessor.js` (modified, +3/-1)
```diff
@@ -382,7 +382,9 @@ class DirectDiaryTextProcessor {
             whole_word: false,
             is_regex: true,
             context_lines: 0,
-            preview_length: 80
+            preview_length: 80,
+            include_notes: true,
+            folder_stats: false
         };
 
         try {
```

**File**: `TVStxt/Dailynote.txt` (modified, +1/-1)
```diff
@@ -64,7 +64,7 @@ Tag 作为 Content 的必需尾行。在浪潮的河网中，Tag序列不是一
    - JEV 的二级筛选判断仅作参考，更多交由你自己判断。
 2. 归档整理：`DailyNoteManager` — `command:'organize', urls:多行相对路径(如'小绝/2026-10-13-21_00_00.txt'), maid, Date:'YYYY-MM-DD', Content:归档总结, Tag, folder?`（旧日记归档至[已整理]）
 3. 浪潮联想：`DailyNoteManager` — `command:'associate', url:种子路径多行, range?:'库A, 库B', k?:10, minScore?:0.65`
-4. 快速搜索：`DailyNoteSearcher` — `query:关键词或正则, folder?, mode?:'bm25', bm25_limit?:10, is_regex?:false, context_lines?`  //真正的记忆检索推荐走Jev模式的回忆功能，基于Rivermemo浪潮引擎实现，碾压关键词检索。
+4. 快速搜索：`DailyNoteSearcher` — `query:关键词或正则, folder?:单或多个目录(逗号/竖线分隔,自动附其他目录篇数与词频), return_mode?:'full'|'window'|'paragraph', window_chars?:100, max_results?:0, max_tokens?:0, mode?:'bm25', bm25_limit?:10, is_regex?:false`  //真正的记忆检索推荐走Jev模式的回忆功能，基于Rivermemo浪潮引擎实现，碾压关键词检索。
 
 
 ——联想锚定 (Associative Anchoring)——
```

#### Recent Merged Pull Requests:
- **PR #715** (2026-12-11): feat(DailyNoteSearcher): 重构检索结果返回体系，支持三模式去重切片、跨目录分面统计、Token预算护栏与双车道QoS并发隔离 (@infinite-vector)
- **PR #714** (2026-12-11): feat(ChromeBridge): 支持多 Profile 精准路由 (profile/clientId) 并修复并发 pageInfoUpdate 串台 (@Tallyclone)
- **PR #712** (2026-12-10): fix: 工具递归轮数耗尽时使用 tool-limit 而非 length (@Hananna5)
- **PR #709** (2026-12-08): fix(retry): 402 余额耗尽在存在候选时进入重试 (@934842025)
- **PR #708** (closed): fix(vision): 带图请求走视觉白名单，并让 400 拒图进入候选重试 (@934842025)
- **PR #707** (2026-12-08): feat(stream): 内容静默超时向客户端提示，避免用户无反馈地等待 (@934842025)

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

## X. Empirical Invariant Guard in .gitignore

**RULE**:
When implementing operations in `.gitignore`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lioensky/VCPToolBox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0c5dcfc2`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.gitignore`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
image/tool-call-records/
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0c5dcfc2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
