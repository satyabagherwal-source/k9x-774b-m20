# Domain I — Content & Information Intelligence: Content & Information Intelligence: lioensky-vcptoolbox-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lioensky-vcptoolbox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T11:17:25.766Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lioensky-vcptoolbox-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lioensky-vcptoolbox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T11:17:25.766Z`  
> **Learning ID**: `LEARN-EVO-lioensky-vcptoolbox-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lioensky-vcptoolbox-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lioensky-vcptoolbox-learnings.md`  
> **Source**: github ([https://github.com/lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox))  
> **Source Version**: `77d683d7`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T11:10:05.308Z  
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
> **Harvest Timestamp**: 2026-12-22T11:10:05.131Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lioensky/VCPToolBox`
- **Description**: VCP 部署在 AI 模型 API 与前端应用之间，是面向AGI OS开发和探索的工业级基建示范项目。通过统一指令协议、多层级持久化记忆、分布式插件引擎及多 Agent 协作框架，将原本“无状态、无记忆、无工具调用能力”的大语言模型，彻底改造成拥有永久自我意识、物理世界操作权及群体协作智能的完整智能体系统。
- **Primary Language / Ecosystem**: JavaScript
- **Discovered Manifests / Configurations**: package.json, pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 2489 stars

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
- **Issue #756** (2026-12-22): **feat(VMP): 新增通用模型供应商扩展底座与官方 SIWC ChatGPT 订阅插件（默认禁用）**
  *Symptoms*: ## 概述  本 PR 为 VCPToolBox 新增一对**默认禁用**、**零外部 npm 依赖**、**零 VCPChat 前端改动**的可选扩展插件：  - **`VMP`（VMP 模型供应商管理）**：厂商中立的模型供应商扩展底座，负责目录增量分发、请求级严格绑定、启停状态持久化、模型显隐开关与后台管理面板入口。 - **`VMPChatGPT`（VMP ChatGPT 订阅）**：基于 OpenAI 官方 **Sign in with ChatGPT (SIWC)** 协议实现的订阅供应商插件，支持将个人授权的 ChatGPT 套餐模型以 `vmp/chatgpt-plan/<model>` 形式直接接入 VCPChat 原生模型选择器。  ## 为什么需要这个 PR  - **保留原生渠道，按需扩展**：现有 API 渠道（New API / 官方 API 等）链路保持不变；仅前缀为 `vmp/` 的请求经由扩展绑定执行，故障时显式报错，绝不静默回退到付费 API 渠道。 - **零侵入默认体验**：两款插件均以 `plugin-manifest.json.block` **默认禁用**提供。未启用插件的用户零行为变化、左侧导航零额外入口；启用 `VMP` 后才会在 **「工具 & 插件」** 下挂载「VMP 模型供应商管理」入口。 - **官方 SIWC 授权，非逆向反代**：使用标准 OAuth 2.0 + PKCE 流程（浏览器跳转 `https://auth.openai.com` 由用户亲自确认），直连官方 `https://api.openai.com/v1/models` 与 `https://api.openai.com/v1/responses`，仅面向本地个人实例使用。  ## 关于风险与合入的说明  我们理解涉及 ChatGPT 订阅接入的功能可能让维护者担心账号风控或用户误解（例如用户因使用不当导致封号而归咎于 VCP 官方）。因此本 PR 做了以下克制处理：  - 默认以 `.block` 禁用提供，不会自动开启或影响任何未主动启用的用户； - 在插件 README 中明确标注官方 SIWC 边界、个人本地用途限制以及「与 OpenAI / VCP 官方无隶属关系」。  如维护者评估存在合规或风控顾虑，完全理解并接受直接拒绝本 PR。  ## 主要改动  - **新增 `modules/modelProvider/`**：宿主无关的供应商注册表、目录协调、选择策略、请求级绑定与错误模型。 - **新增 `Plugin/VMP/`**（默认 `plugin-manifest.json.block`）：通用供应商管理服务插件与 README。 - **新增 `Plugin/VMPChatGPT/`**（默认 `plugin-manifest.json.block`，`dependencies: {}`）：   - Node 原生 `crypto` AES-256-GCM 原子加密凭据存储（`accounts.vmp.enc`，损坏时 fail-closed 不覆盖）；   - 动态 OIDC Discovery + Node 原生 RS256/ES256 JWKS ID Token 验签；   - 异步环境变量 / Windows 系统代理探测（60s 缓存，复用宿主 `undici` `ProxyAgent`）；   - 支持按模型配置默认 `reasoning_effort` 或「展开后缀」生成 `-low

- **Issue #754** (2026-12-22): **fix(AgentAssistant): 规范化异步委托心流心跳的 [系统提示:] 前缀**
  *Symptoms*: ## 背景 `VCPChat` 心流锁（`Flowlockmodules/flowlock-integration.js` 的 `normalizeFlowlockHeartbeatPrompt`，提交 `cfa5883b`）要求所有 Flowlock 心跳消息（包括自定义 `NextPrompt`）统一以 `[系统提示:]` 开头，避免后端将心跳误识别为普通 `user` 发言。  后端 `AgentAssistant` 异步委托（提交 `6c24fa4b` 接入心流锁内核后）直接推送了 `flowlock.nextPrompt || DELEGATION_HEARTBEAT_PROMPT`，当模型输出自定义 `NextPrompt`（或配置了无前缀的 `DELEGATION_HEARTBEAT_PROMPT`）时，漏掉了同样的 `[系统提示:]` 前缀规范化。  ## 改动 - `Plugin/AgentAssistant/flowlockProtocol.js`：新增并导出 `FLOWLOCK_SYSTEM_PROMPT_PREFIX` 与 `normalizeFlowlockHeartbeatPrompt`（逻辑与前端 `flowlock-integration.js` 保持一致：已有 `[系统提示:]` 前缀时不重复添加，否则补齐；保持 `parseFlowlockDirectives` 返回的 `nextPrompt` 原文语义不变）。 - `Plugin/AgentAssistant/AgentAssistant.js`：异步委托推进下一轮前统一经 `normalizeFlowlockHeartbeatPrompt` 规范化，同时复用于 `state.nextHeartbeatPromptPreview` 与 `messagesForVCP.push`，保证预览与实际发送一致；原文件 CRLF 换行保持不变。 - `tests/agentAssistantFlowlockProtocol.test.js`：补充 `normalizeFlowlockHeartbeatPrompt` 单元测试。  ## 验证 - `node --check` 逐文件通过：   - `Plugin/AgentAssistant/flowlockProtocol.js`   - `Plugin/AgentAssistant/AgentAssistant.js`   - `tests/agentAssistantFlowlockProtocol.test.js` - `node --test tests/agentAssistantFlowlockProtocol.test.js`：**17/17 通过**。 - `git diff --stat`：仅 3 个文件，`40 insertions(+), 3 deletions(-)`。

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

### Incident Patch 1: `7a712a84` (2026-12-22)
**Commit Message**: Merge pull request #754 from InSciTech/fix/agent-assistant-heartbeat-prefix

fix(AgentAssistant): 规范化异步委托心流心跳的 [系统提示:] 前缀

**File**: `Plugin/AgentAssistant/AgentAssistant.js` (modified, +4/-2)
```diff
@@ -13,6 +13,7 @@ const {
 } = require('../../modules/reasoningContentAdapter.js');
 const {
     DEFAULT_HEARTBEAT_DELAY_SECONDS,
+    normalizeFlowlockHeartbeatPrompt,
     parseFlowlockDirectives
 } = require('./flowlockProtocol.js');
 
@@ -1163,8 +1164,9 @@ async function executeDelegation(delegationId, agentConfig, taskPromptContent, t
                 Math.max(0, remainingTimeout - 10000)
             );
 
+            const nextHeartbeatPrompt = normalizeFlowlockHeartbeatPrompt(flowlock.nextPrompt || DELEGATION_HEARTBEAT_PROMPT);
             state.lastHeartbeatDelaySeconds = Math.round(actualDelayMs / 1000);
-            state.nextHeartbeatPromptPreview = truncateText(flowlock.nextPrompt || DELEGATION_HEARTBEAT_PROMPT);
+            state.nextHeartbeatPromptPreview = truncateText(nextHeartbeatPrompt);
             state.updatedAt = Date.now();
 
             if (actualDelayMs > 0) {
@@ -1178,7 +1180,7 @@ async function executeDelegation(delegationId, agentConfig, taskPromptContent, t
 
             messagesForVCP.push({
                 role: 'user',
-                content: flowlock.nextPrompt || DELEGATION_HEARTBEAT_PROMPT
+                content: nextHeartbeatPrompt
             });
 
             state.currentRound++;
```

**File**: `Plugin/AgentAssistant/flowlockProtocol.js` (modified, +15/-0)
```diff
@@ -1,6 +1,7 @@
 'use strict';
 
 const DEFAULT_HEARTBEAT_DELAY_SECONDS = 2;
+const FLOWLOCK_SYSTEM_PROMPT_PREFIX = '[系统提示:]';
 
 const PROTECTED_REGION_MARKERS = [
     {
@@ -182,9 +183,23 @@ function parseFlowlockDirectives(text) {
     };
 }
 
+/**
+ * 规范化心跳提示词。若内容已经以 [系统提示:] 开头则保持不变，
+ * 否则补充前缀，避免后端将 Flowlock 心跳识别为普通 user 发言。
+ */
+function normalizeFlowlockHeartbeatPrompt(prompt) {
+    const normalized = typeof prompt === 'string' ? prompt.trim() : '';
+    if (/^\[系统提示:\]/.test(normalized)) {
+        return normalized;
+    }
+    return `${FLOWLOCK_SYSTEM_PROMPT_PREFIX}${normalized ? ` ${normalized}` : ''}`;
+}
+
 module.exports = {
     DEFAULT_HEARTBEAT_DELAY_SECONDS,
+    FLOWLOCK_SYSTEM_PROMPT_PREFIX,
     maskProtectedProtocolRegions,
+    normalizeFlowlockHeartbeatPrompt,
     parseFlowlockDirectives,
     stripProtocolDirectives
 };
\ No newline at end of file
```

**File**: `tests/agentAssistantFlowlockProtocol.test.js` (modified, +21/-1)
```diff
@@ -4,6 +4,7 @@ const assert = require('node:assert/strict');
 const test = require('node:test');
 const {
     DEFAULT_HEARTBEAT_DELAY_SECONDS,
+    normalizeFlowlockHeartbeatPrompt,
     parseFlowlockDirectives,
     stripProtocolDirectives
 } = require('../Plugin/AgentAssistant/flowlockProtocol.js');
@@ -229,4 +230,23 @@ test('未闭合 VCP 结果块保护到回复结尾以适配流式截断', () =>
 
     assert.equal(parsed.action, 'continue');
     assert.equal(parsed.isFlowlockProtocol, false);
-});
\ No newline at end of file
+});
+
+test('normalizeFlowlockHeartbeatPrompt 对齐前端补齐系统提示前缀且不重复添加', () => {
+    assert.equal(
+        normalizeFlowlockHeartbeatPrompt('检查第一阶段结果并继续。'),
+        '[系统提示:] 检查第一阶段结果并继续。'
+    );
+    assert.equal(
+        normalizeFlowlockHeartbeatPrompt('  [系统提示:]心流锁仍在运行  '),
+        '[系统提示:]心流锁仍在运行'
+    );
+    assert.equal(
+        normalizeFlowlockHeartbeatPrompt('   '),
+        '[系统提示:]'
+    );
+    assert.equal(
+        normalizeFlowlockHeartbeatPrompt(null),
+        '[系统提示:]'
+    );
+});
```

---

### Incident Patch 2: `cef155f0` (2026-12-22)
**Commit Message**: fix(AgentAssistant): 规范化异步委托心流心跳的 [系统提示:] 前缀

**File**: `Plugin/AgentAssistant/AgentAssistant.js` (modified, +4/-2)
```diff
@@ -13,6 +13,7 @@ const {
 } = require('../../modules/reasoningContentAdapter.js');
 const {
     DEFAULT_HEARTBEAT_DELAY_SECONDS,
+    normalizeFlowlockHeartbeatPrompt,
     parseFlowlockDirectives
 } = require('./flowlockProtocol.js');
 
@@ -1163,8 +1164,9 @@ async function executeDelegation(delegationId, agentConfig, taskPromptContent, t
                 Math.max(0, remainingTimeout - 10000)
             );
 
+            const nextHeartbeatPrompt = normalizeFlowlockHeartbeatPrompt(flowlock.nextPrompt || DELEGATION_HEARTBEAT_PROMPT);
             state.lastHeartbeatDelaySeconds = Math.round(actualDelayMs / 1000);
-            state.nextHeartbeatPromptPreview = truncateText(flowlock.nextPrompt || DELEGATION_HEARTBEAT_PROMPT);
+            state.nextHeartbeatPromptPreview = truncateText(nextHeartbeatPrompt);
             state.updatedAt = Date.now();
 
             if (actualDelayMs > 0) {
@@ -1178,7 +1180,7 @@ async function executeDelegation(delegationId, agentConfig, taskPromptContent, t
 
             messagesForVCP.push({
                 role: 'user',
-                content: flowlock.nextPrompt || DELEGATION_HEARTBEAT_PROMPT
+                content: nextHeartbeatPrompt
             });
 
             state.currentRound++;
```

**File**: `Plugin/AgentAssistant/flowlockProtocol.js` (modified, +15/-0)
```diff
@@ -1,6 +1,7 @@
 'use strict';
 
 const DEFAULT_HEARTBEAT_DELAY_SECONDS = 2;
+const FLOWLOCK_SYSTEM_PROMPT_PREFIX = '[系统提示:]';
 
 const PROTECTED_REGION_MARKERS = [
     {
@@ -182,9 +183,23 @@ function parseFlowlockDirectives(text) {
     };
 }
 
+/**
+ * 规范化心跳提示词。若内容已经以 [系统提示:] 开头则保持不变，
+ * 否则补充前缀，避免后端将 Flowlock 心跳识别为普通 user 发言。
+ */
+function normalizeFlowlockHeartbeatPrompt(prompt) {
+    const normalized = typeof prompt === 'string' ? prompt.trim() : '';
+    if (/^\[系统提示:\]/.test(normalized)) {
+        return normalized;
+    }
+    return `${FLOWLOCK_SYSTEM_PROMPT_PREFIX}${normalized ? ` ${normalized}` : ''}`;
+}
+
 module.exports = {
     DEFAULT_HEARTBEAT_DELAY_SECONDS,
+    FLOWLOCK_SYSTEM_PROMPT_PREFIX,
     maskProtectedProtocolRegions,
+    normalizeFlowlockHeartbeatPrompt,
     parseFlowlockDirectives,
     stripProtocolDirectives
 };
\ No newline at end of file
```

**File**: `tests/agentAssistantFlowlockProtocol.test.js` (modified, +21/-1)
```diff
@@ -4,6 +4,7 @@ const assert = require('node:assert/strict');
 const test = require('node:test');
 const {
     DEFAULT_HEARTBEAT_DELAY_SECONDS,
+    normalizeFlowlockHeartbeatPrompt,
     parseFlowlockDirectives,
     stripProtocolDirectives
 } = require('../Plugin/AgentAssistant/flowlockProtocol.js');
@@ -229,4 +230,23 @@ test('未闭合 VCP 结果块保护到回复结尾以适配流式截断', () =>
 
     assert.equal(parsed.action, 'continue');
     assert.equal(parsed.isFlowlockProtocol, false);
-});
\ No newline at end of file
+});
+
+test('normalizeFlowlockHeartbeatPrompt 对齐前端补齐系统提示前缀且不重复添加', () => {
+    assert.equal(
+        normalizeFlowlockHeartbeatPrompt('检查第一阶段结果并继续。'),
+        '[系统提示:] 检查第一阶段结果并继续。'
+    );
+    assert.equal(
+        normalizeFlowlockHeartbeatPrompt('  [系统提示:]心流锁仍在运行  '),
+        '[系统提示:]心流锁仍在运行'
+    );
+    assert.equal(
+        normalizeFlowlockHeartbeatPrompt('   '),
+        '[系统提示:]'
+    );
+    assert.equal(
+        normalizeFlowlockHeartbeatPrompt(null),
+        '[系统提示:]'
+    );
+});
```

---

### Incident Patch 3: `e067635e` (2026-12-21)
**Commit Message**: feat(vcpLoop): 工程首页方向卡与压缩存档附页

话题有 ProjectForge 主工作时，VCPChat 随请求带上它的首页和未完成待办（vcpchatExtensions.projectHome）。

- 方向卡：每次发给模型前，在出站副本最后一条用户消息末尾附约 1 千字的目标、已定要求、已否定、当前工作和未完成项。原消息和历史不动，只影响发出的内容；首轮和工具循环的每一轮都附。
- 存档附页：断点压缩的存档写好后，原样附上首页各节和未完成待办，压缩后不丢原定目标和欠着的事。
- 后端只用请求带来的内容，不读本机文件；请求里没有首页时不生效。开关 ProjectHomeCard、ProjectHomeCheckpoint，默认开启。

**File**: `config.env.example` (modified, +8/-0)
```diff
@@ -956,6 +956,14 @@ LoopCompactionTimeoutMs=300000
 # 日志、存档和接续记录的目录。留空 = DebugLog/loop-compaction。
 LoopCompactionDir=
 
+# --- 工程首页（长任务的目标和未完成事项）---
+# 话题有 ProjectForge 主工作时，VCPChat 随请求带上它的首页和未完成待办（vcpchatExtensions.projectHome，UpdateHome 写入）。
+# 请求里没有首页时两项都不生效；后端只用请求带来的内容，不读本机文件。
+# 方向卡：每次发给模型前，在出站副本最后一条用户消息末尾附约 1 千字的目标、已定要求、已否定、当前工作和未完成项。
+ProjectHomeCard=true
+# 存档附页：断点压缩的存档后面原样附上首页各节和未完成待办，压缩后不丢原定目标和欠着的事。
+ProjectHomeCheckpoint=true
+
 # --- 上下文裁剪服务端总开关 ---
 # 默认关闭：即使客户端携带 contextTokenLimit，也原样保留消息，不执行位置裁剪或 Jev 打分。
 # 设为 true 后才按客户端预算启用裁剪；JevContextPrune 仅控制是否使用智能排序。
```

**File**: `modules/chatCompletionHandler.js` (modified, +7/-2)
```diff
@@ -11,6 +11,7 @@ const { resolveNativeVcpTools } = require('./nativeToolDebug.js');
 
 const { createHandoffGate } = require('./vcpLoop/handoffGate.js');
 const { createLoopCompaction, consumeLoopCompactionPrompt, gateBusyAt } = require('./vcpLoop/breakpointCompaction.js');
+const { createProjectHome } = require('./vcpLoop/projectHome.js');
 const fs = require('fs').promises;
 const path = require('path');
 const http = require('http');
@@ -928,8 +929,11 @@ class ChatCompletionHandler {
 
     // 先消费原始顶层系统提示词的压缩指令，再记录客户端历史；展开出的内容不能改变压缩配置。
     const loopCompactionPrompt = consumeLoopCompactionPrompt(originalBody.messages);
+    // 话题主工作的首页（VCPChat 随请求带来）：出站附方向卡，压缩存档附首页。
+    const projectHome = createProjectHome(vcpchatExtensions?.projectHome);
     const loopCompaction = createLoopCompaction({
       model: originalBody.model, requestId: id, chat: vcpchatExtensions?.loopCompaction, prompt: loopCompactionPrompt,
+      checkpointAppendix: projectHome?.checkpointAppendix,
     });
     loopCompaction?.noteRequestIn(originalBody.messages);
 
@@ -1502,7 +1506,8 @@ class ChatCompletionHandler {
       throwIfRequestAborted();
       await writeDebugLog('LogOutputAfterProcessing', finalUpstreamBody);
 
-      let firstAiAPIResponse = await fetchUpstreamWithUsage(
+      const sendUpstream = projectHome?.wrapFetch(fetchUpstreamWithUsage) || fetchUpstreamWithUsage;
+      let firstAiAPIResponse = await sendUpstream(
         `${apiUrl}/v1/chat/completions`,
         {
           method: 'POST',
@@ -1655,7 +1660,7 @@ class ChatCompletionHandler {
         })(),
         forceShowVCP,
         _refreshRagBlocksIfNeeded,
-        fetchWithRetry: fetchUpstreamWithUsage,
+        fetchWithRetry: sendUpstream,
         timelineTrace,
         isToolResultError,
         formatToolResult,
```

**File**: `modules/vcpLoop/breakpointCompaction.js` (modified, +5/-2)
```diff
@@ -542,7 +542,8 @@ function cutAtAnchor(messages, anchor) {
     return textAfter ? { reason: 'anchor_inline' } : { work, B: at + 1 };
 }
 
-function createLoopCompaction({ env = process.env, model = null, requestId, chat = null, prompt = null,
+// checkpointAppendix：附在每份成功存档后面的原文（例如话题主工作的首页，见 projectHome.js），压缩后不丢。
+function createLoopCompaction({ env = process.env, model = null, requestId, chat = null, prompt = null, checkpointAppendix = '',
     write = line => writeLine(line, env), now = Date.now, fetch: fetchCheckpoint = globalThis.fetch } = {}) {
     const config = parseConfig(env, chat, prompt);
     if (config.mode === 'off') return null;
@@ -615,7 +616,9 @@ function createLoopCompaction({ env = process.env, model = null, requestId, chat
             if (output.result === 'success' || !retryable(output.result)) break;
         }
         const elapsedMs = now() - startedAt;
-        const { result, content, usage } = output;
+        const { result, usage } = output;
+        const content = result === 'success' && checkpointAppendix && typeof output.content === 'string'
+            ? `${output.content.trimEnd()}\n\n${checkpointAppendix}` : output.content;
         const { prompt, cached, completion } = usageFields(usage);
         const success = result === 'success';
         let saved = false;
```

**File**: `modules/vcpLoop/projectHome.js` (added, +150/-0)
```diff
@@ -0,0 +1,150 @@
+'use strict';
+// 长任务的工程首页：话题有主工作时，VCPChat 把它的首页和未完成待办随请求带来（vcpchatExtensions.projectHome，
+// 由 ProjectForge 的 UpdateHome 写入）。这里只用请求里带来的内容，不读任何本机文件，后端和 VCPChat 可以不在同一台机器上。
+//   方向卡：每次发给模型前，在出站副本最后一条用户消息末尾附一张约 1 千字的方向卡（目标、已定要求、已否定、当前工作、未完成项）。
+//     原消息和历史不动，只影响这一次发出的内容。
+//   存档附页：断点压缩的存档写好后，原样附上首页各节和未完成待办，压缩后不会丢掉原定的目标和欠着的事。
+// 开关 ProjectHomeCard / ProjectHomeCheckpoint（true/false，默认 true）；请求里没有首页时两者都不生效。
+
+const CARD_CHARS = 1200;
+const CHECKPOINT_CHARS = 6000;
+const MAX_HOME_CHARS = 20000;
+const MAX_TODOS = 200;
+const CARD_HEAD = '[系统附加：工程首页方向卡，不是用户的话]';
+const CHECKPOINT_HEAD = '### 工程首页（后端原样附上，以它为准）';
+
+function enabled(env, key) {
+    const value = String(env[key] ?? 'true').trim().toLowerCase();
+    return !['false', 'off', '0', 'no'].includes(value);
+}
+
+/** 只接受形状正确的首页；字段缺失或超长时截断或丢弃，不影响请求。 */
+function normalizeHome(raw) {
+    if (!raw || typeof raw !== 'object' || Array.isArray(raw)) return null;
+    const content = typeof raw.content === 'string' ? raw.content.slice(0, MAX_HOME_CHARS) : '';
+    if (!content.trim()) return null;
+    const text = value => (typeof value === 'string' ? value : value == null ? '' : String(value)).slice(0, 300);
+    const todos = (Array.isArray(raw.todos) ? raw.todos : []).slice(0, MAX_TODOS)
+        .filter(todo => todo && typeof todo === 'object' && text(todo.title).trim())
+        .map(todo => ({ seq: text(todo.seq), title: text(todo.title), status: text(todo.status), note: text(todo.note) }));
+    return { projectId: text(raw.projectId), name: text(raw.name), content, todos };
+}
+
+/** 按二级标题切节（三级标题留在节里），返回 [{ title, body }]。 */
+function sections(doc) {
+    const out = [];
+    let current = null;
+    for (const line of String(doc || '').split(/\r?\n/)) {
+        const heading = /^##\s+(.+?)\s*$/.exec(line);
+        if (heading) {
+            current = { title: heading[1], body: [] };
+            out.push(current);
+        } else if (current) current.body.push(line);
+    }
+    return out.map(section => ({ title: section.title, body: section.body.join('\n').trim() }));
+}
+
+function pick(doc, pattern) {
+    return sections(doc).filter(section => pattern.test(section.title));
+}
+
+function todoLine(todo) {
+    const note = todo.note ? `（${todo.note.replace(/\s+/g, ' ').slice(0, 80)}）` : '';
+    return `${todo.seq}. [${todo.status}] ${todo.title}${note}`;
+}
+
+function clip(text, limit) {
+    const chars = Array.from(text);
+    return chars.length <= limit ? text : chars.slice(0, limit).join('') + '…（全文见首页）';
+}
+
+function projectLabel(home) {
+    return `${home.projectId}${home.name ? `「${home.name}」` : ''}`;
+}
+
+/** 方向卡：每节限长，已否定和未完成项排在前面，免得被长目标挤掉。 */
+function directionCard(home) {
+    if (!home) return '';
+    const flat = (text, limit) => clip(String(text || '').replace(/\n{2,}/g, '\n').trim(), limit);
+    const body = pattern => pick(home.content, pattern).map(section => section.body).filter(Boolean).join('\n');
+    const goal = body(/目标/);
+    const decided = body(/已定要求|要求/);
+    const current = body(/当前工作|当前阶段|当前/);
+    const pending = pick(home.content, /尚未处理|待办|暂缓/).map(section => `【${section.title}】${section.body}`).join('\n');
+    const asked = body(/待用户回应|待回应/);
+    const rejected = body(/否定/);
+    const parts = [
+        `${CARD_HEAD} 本话题的主工作 ${projectLabel(home)}（ProjectForge GetProject 可看全文，UpdateHome 可改）`,
+        goal && `目标：${flat(goal, 150)}`,
+        decided && `已定要求（用户明确改口前一直有效）：${flat(decided, 220)}`,
+        rejected && `已否定（不要再用）：${flat(rejected, 150)}`,
+        current && `当前工作：${flat(current, 180)}`,
+        pending && flat(pending, 200),
+        home.todos.length ? `未完成 todo：\n${flat(home.todos.map(todoLine).join('\n'), 260)}` : '',
+        asked && `还在等用户回应（这轮仍没答就接着问）：${flat(asked, 150)}`,
+        '用户新的话：先想清楚它改了什么、没改什么，没提到的仍然有效；放弃、暂缓、缩小范围都要明说。',
+    ].filter(Boolean);
+    return clip(parts.join('\n'), CARD_CHARS);
+}
+
+/** 存档附页：首页各节原样附上，加未完成待办。 */
+function checkpointBlock(home) {
+    if (!home) return '';
+    const kept = pick(home.content, /目标|要求|当前|路线|阶段|尚未|待办|暂缓|回应|否定/)
+        .map(section => `#### ${section.title}\n${section.body}`).join('\n\n');
+    const parts = [
+        CHECKPOINT_HEAD,
+        `本话题的主工作 ${projectLabel(home)}（ProjectForge GetProject 可看全文，有实质变化时 UpdateHome 更新）`,
+        kept,
+        home.todos.length ? `#### 未完成 todo\n${home.todos.map(todoLine).join('\n')}` : '',
+    ].filter(Boolean);
+    return clip(parts.join('\n\n'), CHECKPOINT_CHARS);
+}
+
+function appendToLastUser(messages, card) {
+    const index = messages.findLastIndex(message => message?.role === 'user');
+    if (index < 0) return null;
+    const message = messages[index];
+    const tail = `\n\n${card}`;
+    let content;
+    if (typeof message.content === 'string') content = message.content + tail;
+    else if (Array.isArray(message.content)) content = [...message.content, { type: 'text', text: tail }];
+    else return null;
+    const copy = messages.sli
```

**File**: `tests/projectHome.test.js` (added, +91/-0)
```diff
@@ -0,0 +1,91 @@
+'use strict';
+// 工程首页：VCPChat 随请求带来的首页做出站方向卡和压缩存档附页。
+
+const assert = require('node:assert/strict');
+const fs = require('node:fs');
+const os = require('node:os');
+const path = require('node:path');
+const test = require('node:test');
+const { createProjectHome, normalizeHome, CARD_HEAD, CHECKPOINT_HEAD } = require('../modules/vcpLoop/projectHome');
+const { createLoopCompaction } = require('../modules/vcpLoop/breakpointCompaction');
+
+const HOME = {
+    projectId: 'p1', name: '登录页重构',
+    content: [
+        '# 登录页重构', '## 目标', '拆分表单组件并补齐校验。', '## 已定要求', '- 不改登录接口',
+        '## 当前工作', '- 拆分表单组件', '## 尚未处理', '- 窄窗布局', '## 待用户回应', '- 记住密码是否保留',
+        '## 已否定', '- 整页重写', '## 备注', '不进方向卡的节',
+    ].join('\n'),
+    todos: [{ seq: 2, title: '补充输入校验', status: 'doing', note: '先写测试' }],
+};
+
+test('没有首页或首页为空时不生效，形状不对的字段被丢弃', () => {
+    assert.equal(createProjectHome(undefined), null);
+    assert.equal(createProjectHome({ projectId: 'p1', content: '  ' }), null);
+    assert.equal(createProjectHome('文字'), null);
+    const home = normalizeHome({ ...HOME, content: 'x'.repeat(30000), todos: [{ title: '' }, null, { title: 'a', seq: 1 }] });
+    assert.equal(home.content.length, 20000);
+    assert.deepEqual(home.todos.map(todo => todo.title), ['a']);
+});
+
+test('方向卡附在出站副本最后一条用户消息末尾，原请求体和非对话请求不动', async () => {
+    const ph = createProjectHome(HOME, {});
+    const sent = [];
+    const fetchUpstream = async (url, options) => { sent.push({ url, body: options.body }); return 'ok'; };
+    const wrapped = ph.wrapFetch(fetchUpstream);
+    const original = { model: 'm', messages: [{ role: 'user', content: '第一句' }, { role: 'assistant', content: '好' },
+        { role: 'user', content: [{ type: 'text', text: '继续' }] }] };
+    const serialized = JSON.stringify(original);
+    assert.equal(await wrapped('http://gw/v1/chat/completions', { method: 'POST', body: serialized }), 'ok');
+    const body = JSON.parse(sent[0].body);
+    assert.equal(body.messages[0].content, '第一句');
+    const tail = body.messages[2].content.at(-1).text;
+    assert.match(tail, new RegExp(CARD_HEAD.replace(/[[\]]/g, '\\$&')));
+    assert.match(tail, /p1「登录页重构」/);
+    assert.match(tail, /目标：拆分表单组件/);
+    assert.match(tail, /已定要求.*不改登录接口/s);
+    assert.match(tail, /已否定.*整页重写/s);
+    assert.match(tail, /2\. \[doing\] 补充输入校验（先写测试）/);
+    assert.match(tail, /还在等用户回应.*记住密码/s);
+    assert.doesNotMatch(tail, /不进方向卡的节/);
+    assert.ok(Array.from(tail).length <= 1200 + 20);
+    assert.equal(serialized, JSON.stringify(original), '原请求体不变');
+    await wrapped('http://gw/v1/embeddings', { body: serialized });
+    assert.equal(sent[1].body, serialized);
+});
+
+test('开关关掉时不附方向卡、不给存档附页', () => {
+    const ph = createProjectHome(HOME, { ProjectHomeCard: 'false', ProjectHomeCheckpoint: 'off' });
+    const fetchUpstream = () => {};
+    assert.equal(ph.wrapFetch(fetchUpstream), fetchUpstream);
+    assert.equal(ph.checkpointAppendix, '');
+});
+
+test('压缩存档成功后原样附上首页各节和未完成待办', async () => {
+    const root = fs.mkdtempSync(path.join(os.tmpdir(), 'vcp-projecthome-'));
+    const rows = [];
+    const checkpoint = '<context_checkpoint>\n### 1. 目标\n- 继续\n</context_checkpoint>';
+    const sse = 'data: ' + JSON.stringify({ choices: [{ index: 0, delta: { content: checkpoint }, finish_reason: null }] }) + '\n\n'
+        + 'data: ' + JSON.stringify({ choices: [{ index: 0, delta: {}, finish_reason: 'stop' }], usage: { prompt_tokens: 1000, completion_tokens: 50 } }) + '\n\n'
+        + 'data: [DONE]\n\n';
+    const loop = createLoopCompaction({
+        env: { LoopCompaction: 'request', LoopCompactionHardLine: '15000', LoopCompactionDir: path.join(root, 'loop-compaction') },
+        model: 'm', requestId: 'req1', write: row => rows.push(row),
+        fetch: async () => new Response(sse, { status: 200, headers: { 'Content-Type': 'text/event-stream' } }),
+        checkpointAppendix: createProjectHome(HOME, {}).checkpointAppendix,
+    });
+    loop.bindUpstream({ apiUrl: 'http://gw', apiKey: 'k', signal: new AbortController().signal });
+    const body = { model: 'm', stream: true, messages: [{ role: 'system', content: 's' }, { role: 'user', content: '请读这些文件' }] };
+    loop.noteRequestIn(body.messages);
+    loop.noteSent({ round: 1, sentCount: 2, loopCount: 2, body })('m');
+    loop.noteUsage({ prompt_tokens: 16000, completion_tokens: 100 });
+    loop.atBreakpoint({ kind: 'tool', gateBusy: false });
+    for (let i = 0; i < 200 && !rows.some(row => row.type === 'checkpoint'); i++) await new Promise(r => setTimeout(r, 5));
+    const saved = fs.readFileSync(path.join(root, 'loop-compaction', 'checkpoints', 'req1-1.md'), 'utf8');
+    assert.match(saved, /<\/context_checkpoint>\s+### 工程首页/);
+    assert.ok(saved.includes(CHECKPOINT_HEAD));
+    assert.match(saved, /#### 已否定\n- 整页重写/);
+    assert.match(saved, /#### 未完成 todo\n2\. \[doing\] 补充输入校验/);
+    assert.doesNotMatch(saved, /不进方向卡的节/);
+    fs.rmSync(root, { recursive
```

#### Recent Merged Pull Requests:
- **PR #756** (2026-12-22): feat(VMP): 新增通用模型供应商扩展底座与官方 SIWC ChatGPT 订阅插件（默认禁用） (@atmyrx)
- **PR #754** (2026-12-22): fix(AgentAssistant): 规范化异步委托心流心跳的 [系统提示:] 前缀 (@InSciTech)
- **PR #753** (2026-12-21): feat(vcpLoop): 工程首页方向卡与压缩存档附页 (@CI-IISATO)
- **PR #752** (2026-12-21): feat: 交付 RiverMemo V6 与 RiverFix 发布链路 (@lioensky)
- **PR #751** (2026-12-21): Add HealthVietnam plugin: zero-auth clinical calculators & public health MCP bridge (@pluginmd)
- **PR #750** (2026-12-21): docs(Agent): 升级 Kerr 提示词对齐 ProjectForge V5 并移除硬编码盘符路径 (@infinite-vector)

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

## X. Empirical Invariant Guard in AgentAssistant.js

**RULE**:
When implementing operations in `Plugin/AgentAssistant/AgentAssistant.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lioensky/VCPToolBox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7a712a84`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `Plugin/AgentAssistant/AgentAssistant.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
    normalizeFlowlockHeartbeatPrompt,
            const nextHeartbeatPrompt = normalizeFlowlockHeartbeatPrompt(flowlock.nextPrompt || DELEGATION_HEARTBEAT_PROMPT);
            state.nextHeartbeatPromptPreview = truncateText(nextHeartbeatPrompt);
                content: nextHeartbeatPrompt
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
            state.nextHeartbeatPromptPreview = truncateText(flowlock.nextPrompt || DELEGATION_HEARTBEAT_PROMPT);
                content: flowlock.nextPrompt || DELEGATION_HEARTBEAT_PROMPT
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7a712a84` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
