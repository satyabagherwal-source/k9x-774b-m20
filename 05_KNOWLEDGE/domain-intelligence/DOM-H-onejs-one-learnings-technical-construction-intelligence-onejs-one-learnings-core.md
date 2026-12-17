# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: onejs-one-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "onejs-one-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T12:30:23.675Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-onejs-one-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [onejs-one-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T12:30:23.675Z`  
> **Learning ID**: `LEARN-EVO-onejs-one-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from onejs-one-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/onejs-one-learnings.md`  
> **Source**: github ([https://github.com/onejs/one](https://github.com/onejs/one))  
> **Source Version**: `bd49b77c`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T12:29:39.955Z  
> **Learning ID**: `learn-github-onejs-one`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): onejs/one

> **Canonical Artifact**: `07_PROJECT_LEARNING/onejs-one-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/onejs/one](https://github.com/onejs/one))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-17T12:29:39.951Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `onejs/one`
- **Description**: The fastest cross-platform framework: native apps and the web from one binary.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 4773 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `packages/one/types/packages/one-native-engine/src/engine.d.ts`
```
import { type CompilerPlugin } from "../../one-bundler/src/types.js";
import type { NativeBundle, NativePlatform, NativeAotModule, NativeUpdate, Revision } from "./types.js";
import type { BunPlugin } from "../../one-bundler/src/userBunPlugins.js";
export interface NativeEngineOptions {
    root: string;
    entry: string;
    platform: NativePlatform;
    cacheDir: string;
    dependencyRoot?: string;
    bun?: string;
    serverUrl?: string;
    hotPath?: string;
    deferredRouteUrl?: string;
    reactDevtools?: string;
    define?: Record<string, string>;
    alias?: Record<string, string>;
    conditions?: readonly string[];
    projectPackages?: readonly string[];
    plugins?: readonly CompilerPlugin[];
    bunPlugins?: readonly BunPlugin[];
    assetUrl?: (file: string) => string;
    onUpdate?: (update: NativeUpdate) => void;
    rebuildSwiftHost?: () => Promise<void>;
}
export type WebEngineOptions = Omit<NativeEngineOptions, 'platform'> & {
    platform: 'web';
    refreshRouteRoot: string;
    watch?: boolean;
};
export declare function createNativeDevEngine(options: NativeEngineOptions): Promise<{
    update: (changed: string[]) => Promise<NativeBundle>;
    waitForUpdates(): Promise<void>;
    prepareRoutes(ids: readonly string[]): Promise<void>;
    prepareAllRoutes(): Promise<void>;
    routeBundle(id: string, requestedEpoch: string | null, requestedSequence: string | null, installed: string | null): Promise<NativeBundle | {
        stale: Revision;
    } | undefined>;
    getAotGraph: () => Promise<{
        entry: string;
        define: Record<string, string>;
        modules: NativeAotModule[];
    }>;
    getSourceMap: (sourceUrl: string) => string | undefined;
    revision: () => Promise<{
        epoch: `${string}-${string}-${string}-${string}-${string}`;
        sequence: number;
    }>;
    moduleIds: () => Promise<string[]>;
    getBundle(): Promise<NativeBundle>;
    getModuleSource: (embeddedModule: (id: string) => string | undefined) => Promise<{
        code: string;
        map: string;
        revision: Revision;
        workerEntries?: ReadonlyMap<string, string>;
        imports: {
            [k: string]: "cjs" | "esm";
        };
    }>;
    close(): Promise<void>;
}>;
export declare function createWebDevEngine(options: WebEngineOptions): Promise<{
    update: (changed: string[]) => Promise<NativeBundle>;
    waitForUpdates(): Promise<void>;
    prepareRoutes(ids: readonly string[]): Promise<void>;
    prepareAllRoutes(): Promise<void>;
    routeBundle(id: string, requestedEpoch: string | null, requestedSequence: string | null, installed: string | null): Promise<NativeBundle | {
        stale: Revision;
    } | undefined>;
    getAotGraph: () => Promise<{
        entry: string;
        define: Record<string, string>;
        modules: NativeAotModule[];
    }>;
    getSourceMap: (sourceUrl: string) => string | undefined;
    revision: () => Promise<{
        epoch: `${string}-${string}-${string}-${string}-${string}`;
        sequence: number;
    }>;
    moduleIds: () => Promise<string[]>;
    getBundle(): Promise<NativeBundle>;
    getModuleSource: (embeddedModule: (id: string) => string | undefined) => Promise<{
        code: string;
        map: string;
        revision: Revision;
        workerEntries?: ReadonlyMap<string, string>;
        imports: {
            [k: string]: "cjs" | "esm";
        };
    }>;
    close(): Promise<void>;
}>;
export declare function buildNativeBundle(options: Omit<NativeEngineOptions, 'serverUrl' | 'onUpdate'>): Promise<{
    code: string;
    map: string;
    revision: Revision;
    workerEntries?: ReadonlyMap<string, string>;
    mode: "production";
    aot: {
        entry: string;
        define: Record<string, string>;
        modules: NativeAotModule[];
    };
}>;
export declare function buildNativeModuleSource(options: Omit<NativeEngineOptions, 'serverUrl' | 'onUpdate'>, embeddedModule: (id: string) => string | undefined): Promise<{
    code: string;
    map: string;
    revision: Revision;
    workerEntries?: ReadonlyMap<string, string>;
    imports: {
        [k: string]: "cjs" | "esm";
    };
}>;

```

### Core Architecture Module: `packages/one/types/packages/one-native-engine/src/nativeDevRequest.d.ts`
```
import type { NativeBundle, Revision } from "./types.js";
export declare const deferredRoutePath = "/__one/route.js";
export declare const deferredRouteNativeRevisionParam = "nativeRevision";
export declare const nativeSwiftInputsParam = "swiftInputs";
export declare function serveDeferredRoute(query: URLSearchParams, bundle: (id: string, epoch: string | null, sequence: string | null, installed: string | null) => Promise<NativeBundle | {
    stale: Revision;
} | undefined>, headers?: Record<string, string>): Promise<Response>;
export declare function isSameOriginDevRequest(request: Request): boolean;
export type NativeSocketData = {
    kind: 'native';
    epoch: string | null;
    sequence: string | null;
    peach: 'ios' | 'android' | false;
};
export declare function nativeDevStatus(root: string): Response;
export declare function isNativeDevRequest({ pathname, searchParams }: URL): boolean;

```

### Core Architecture Module: `packages/one/types/packages/one-native-engine/src/server.d.ts`
```
import { type ServerWebSocket } from 'bun';
import { type NativeEngineOptions } from "./engine.js";
import { type NativeSocketData } from "./nativeDevRequest.js";
import type { NativeAppManifest } from "../../one-bundler/src/projectOptions.js";
type NativeClient = Pick<ServerWebSocket<unknown>, 'send' | 'readyState' | 'terminate'>;
export declare function createNativeDevRoutes(options: NativeEngineOptions & {
    serverUrl: string;
    editor?: string;
    nativeApp?: NativeAppManifest;
    serveDOM?: (path: string) => Promise<Blob | undefined>;
}): {
    readonly ready: Promise<{
        update: (changed: string[]) => Promise<import("./types.js").NativeBundle>;
        waitForUpdates(): Promise<void>;
        prepareRoutes(ids: readonly string[]): Promise<void>;
        prepareAllRoutes(): Promise<void>;
        routeBundle(id: string, requestedEpoch: string | null, requestedSequence: string | null, installed: string | null): Promise<import("./types.js").NativeBundle | {
            stale: import("./types.js").Revision;
        } | undefined>;
        getAotGraph: () => Promise<{
            entry: string;
            define: Record<string, string>;
            modules: import("./types.js").NativeAotModule[];
        }>;
        getSourceMap: (sourceUrl: string) => string | undefined;
        revision: () => Promise<{
            epoch: `${string}-${string}-${string}-${string}-${string}`;
            sequence: number;
        }>;
        moduleIds: () => Promise<string[]>;
        getBundle(): Promise<import("./types.js").NativeBundle>;
        getModuleSource: (embeddedModule: (id: string) => string | undefined) => Promise<{
            code: string;
            map: string;
            revision: import("./types.js").Revision;
            workerEntries?: ReadonlyMap<string, string>;
            imports: {
                [k: string]: "cjs" | "esm";
            };
        }>;
        close(): Promise<void>;
    }>;
    fetch: (request: Request, upgrade: (data: NativeSocketData) => boolean) => Promise<Response | 'upgraded' | undefined>;
    socket: {
        open(client: NativeClient, data: NativeSocketData): void;
        close(client: NativeClient): void;
        message(client: NativeClient, data: string | Buffer): void;
    };
    reload(): void;
    regeneratePeach(): Promise<void>;
    close(): Promise<void>;
};
export type NativeDevRoutes = ReturnType<typeof createNativeDevRoutes>;
export declare function createNativeDevServer(options: Omit<Parameters<typeof createNativeDevRoutes>[0], 'serverUrl'> & {
    serverUrl?: string;
    port?: number;
    host?: string;
}): Promise<{
    url: string;
    engine: {
        update: (changed: string[]) => Promise<import("./types.js").NativeBundle>;
        waitForUpdates(): Promise<void>;
        prepareRoutes(ids: readonly string[]): Promise<void>;
        prepareAllRoutes(): Promise<void>;
        routeBundle(id: string, requestedEpoch: string | null, requestedSequence: string | null, installed: string | null): Promise<import("./types.js").NativeBundle | {
            stale: import("./types.js").Revision;
        } | undefined>;
        getAotGraph: () => Promise<{
            entry: string;
            define: Record<string, string>;
            modules: import("./types.js").NativeAotModule[];
        }>;
        getSourceMap: (sourceUrl: string) => string | undefined;
        revision: () => Promise<{
            epoch: `${string}-${string}-${string}-${string}-${string}`;
            sequence: number;
        }>;
        moduleIds: () => Promise<string[]>;
        getBundle(): Promise<import("./types.js").NativeBundle>;
        getModuleSource: (embeddedModule: (id: string) => string | undefined) => Promise<{
            code: string;
            map: string;
            revision: import("./types.js").Revision;
            workerEntries?: ReadonlyMap<string, string>;
            imports: {
                [k: string]: "cjs" | "esm";
            };
        }>;
        close(): Promise<void>;
    };
    reload: () => void;
    regeneratePeach: () => Promise<void>;
    close(): Promise<void>;
}>;
export {};

```

### Core Architecture Module: `packages/one/types/packages/one-native-engine/src/types.d.ts`
```
import type { BuildEnvironment } from "../../one-bundler/src/types.js";
export type NativePlatform = Exclude<BuildEnvironment['platform'], 'web'>;
export interface Revision {
    epoch: string;
    sequence: number;
}
export interface NativeModule {
    exports: unknown;
}
export type ModuleFactory = (module: NativeModule, exports: unknown, require: (specifier: string) => unknown, $RefreshReg$: ((type: unknown, id: string) => void) | undefined, $RefreshSig$: RefreshRuntime['createSignatureFunctionForTransform'] | undefined, __filename: string, __dirname: string, __import: (specifier: string) => Promise<unknown>, __isCommonJS: (specifier: string) => boolean) => void | Promise<void>;
export interface ModuleDefinition {
    id: string;
    format: 'esm' | 'cjs';
    dependencies: Record<string, string>;
    ordinal?: number;
    factory: ModuleFactory;
}
export interface RefreshRuntime {
    injectIntoGlobalHook: (target: typeof globalThis) => void;
    register: (type: unknown, id: string) => void;
    getFamilyByType: (type: unknown) => RefreshFamily | undefined;
    isLikelyComponentType: (type: unknown) => boolean;
    createSignatureFunctionForTransform: () => (...args: unknown[]) => unknown;
    performReactRefresh: () => RefreshUpdate | null;
}
export type RefreshFamily = {
    current: unknown;
};
export type RefreshUpdate = {
    updatedFamilies: ReadonlySet<RefreshFamily>;
    staleFamilies: ReadonlySet<RefreshFamily>;
};
export type UpdateResult = {
    type: 'refresh';
} | {
    type: 'reload';
    reason: string;
};
export interface NativeRuntime {
    disconnect: () => void;
    start: (revision: Revision, modules: ModuleDefinition[], entry: string) => unknown;
    apply: (revision: Revision, modules: ModuleDefinition[], removed: string[]) => UpdateResult;
    register: (revision: Revision, modules: ModuleDefinition[]) => void;
    refreshFamily: RefreshRuntime['getFamilyByType'];
    onRefresh: (listener: (update: RefreshUpdate) => boolean) => () => void;
    require: (id: string) => unknown;
    revision: () => Revision;
}
export interface NativeDevHost {
    bundleURL?: string;
    nativeRevision?: string;
    reload: () => void;
    error: (message: string) => void;
    status?: (text?: string) => void;
    evaluateChunk?: (code: string) => Promise<void>;
    connectConsole?: (socket: WebSocket) => void;
    onConnect?: (disconnect: () => void) => void;
}
export type NativeConsoleLevel = 'log' | 'info' | 'warn' | 'error' | 'debug';
export interface NativeBundle {
    code: string;
    map: string;
    revision: Revision;
    readonly workerEntries?: ReadonlyMap<string, string>;
}
export interface NativeReleaseBundle extends NativeBundle {
    mode: 'production';
    aot: NativeAotGraph;
}
export interface NativeAotModule {
    id: string;
    sourcePath?: string;
    format?: 'esm' | 'cjs';
    map?: string;
    contents: string;
    loader: 'js' | 'jsx' | 'ts' | 'tsx' | 'json';
    dependencies: Record<string, string>;
}
export interface NativeAotGraph {
    entry: string;
    modules: NativeAotModule[];
    define: Record<string, string>;
}
export type NativeUpdate = {
    type: 'update';
    bundle: NativeBundle;
} | {
    type: 'error';
    message: string;
} | {
    type: 'building';
};


```

### Core Architecture Module: `packages/one/types/packages/one-native-engine/src/web.d.ts`
```
import { createWebEntry } from "../../one-bundler/src/webEntry.js";
import type { NativeDevRoutes } from "./server.js";
import type { CompilerPlugin } from "../../one-bundler/src/types.js";
export declare function createWebDevServer(options: {
    root: string;
    routerRoot?: string;
    oneOptions?: Parameters<typeof createWebEntry>[0]['oneOptions'];
    flags?: Parameters<typeof createWebEntry>[0]['flags'];
    cacheDir: string;
    bun?: string;
    host?: string;
    port?: number;
    watch?: boolean;
    serverUrl?: string;
    publicDir?: string;
    clientEnvironment?: Record<string, string>;
    serverEnvironment?: Record<string, string>;
    clientPlugins?: readonly CompilerPlugin[];
    serverPlugins?: readonly CompilerPlugin[];
    renderer?: string;
    request?: (request: Request) => Response | undefined | Promise<Response | undefined>;
    documentHeaders?: HeadersInit;
    native?: {
        platform: 'ios' | 'macos' | 'android';
        start(serverUrl: string): Promise<NativeDevRoutes>;
    };
}): Promise<{
    url: URL;
    close(): Promise<void>;
}>;

```

### Core Architecture Module: `packages/one/types/packages/one/native/android/sdk/types/android.app.appsearch.util.d.ts`
```
// generated by native/android/sdk-generator/generate.ts; do not edit
import type { GenericDocument as android_app_appsearch_GenericDocument } from "./android.app.appsearch.js"
import type { Object as java_lang_Object } from "./java.lang.js"
type $Implement<T> = T | Partial<T>
export declare class DocumentIdUtil extends java_lang_Object {
  protected constructor()
  static createQualifiedId(packageName: string, databaseName: string, document: android_app_appsearch_GenericDocument) : string
  static createQualifiedId(packageName: string, databaseName: string, namespace: string, id: string) : string
}

```

### Core Architecture Module: `packages/one/types/packages/one/native/android/sdk/types/android.icu.util.d.ts`
```
// generated by native/android/sdk-generator/generate.ts; do not edit
import type { BigDecimal as android_icu_math_BigDecimal } from "./android.icu.math.js"
import type { DateFormat as android_icu_text_DateFormat } from "./android.icu.text.js"
import type { Cloneable as java_lang_Cloneable, Enum as java_lang_Enum, Number as java_lang_Number, Object as java_lang_Object, RuntimeException as java_lang_RuntimeException, Throwable as java_lang_Throwable } from "./java.lang.js"
import type { Collection as java_util_Collection, Currency as java_util_Currency, Date as java_util_Date, Iterator as java_util_Iterator, List as java_util_List, Locale as java_util_Locale, Set as java_util_Set } from "./java.util.js"
type $Implement<T> = T | Partial<T>
/** @since API 24 */ export declare class BuddhistCalendar extends GregorianCalendar {
  constructor()
  constructor(zone: TimeZone)
  constructor(zone: TimeZone, locale: ULocale)
  constructor(zone: TimeZone, aLocale: java_util_Locale)
  constructor(locale: ULocale)
  constructor(year: number, month: number, date: number)
  constructor(year: number, month: number, date: number, hour: number, minute: number, second: number)
  constructor(date: java_util_Date)
  constructor(aLocale: java_util_Locale)
  compareTo(that: Calendar) : number
  compareTo(o: Calendar) : number
  equals(obj: unknown) : boolean
  getActualMaximum(field: number) : number
  getActualMinimum(field: number) : number
  getType() : string
  hashCode() : number
  isEquivalentTo(other: Calendar) : boolean
  roll(field: number, amount: number) : void
  roll(field: number, up: boolean) : void
  toString() : string
  static readonly BE: 0
}
/** @since API 24 */ export declare abstract class Calendar extends java_lang_Object {
  protected constructor()
  add(field: number, amount: number) : void
  after(when: unknown) : boolean
  before(when: unknown) : boolean
  clear() : void
  clear(field: number) : void
  clone() : any
  compareTo(that: Calendar) : number
  compareTo(o: Calendar) : number
  equals(obj: unknown) : boolean
  fieldDifference(when: java_util_Date, field: number) : number
  get(field: number) : number
  getActualMaximum(field: number) : number
  getActualMinimum(field: number) : number
  getDateTimeFormat(dateStyle: number, timeStyle: number, loc: ULocale) : android_icu_text_DateFormat
  getDateTimeFormat(dateStyle: number, timeStyle: number, loc: java_util_Locale) : android_icu_text_DateFormat
  getDisplayName(loc: ULocale) : string
  getDisplayName(loc: java_util_Locale) : string
  getFieldCount() : number
  getFirstDayOfWeek() : number
  getGreatestMinimum(field: number) : number
  getLeastMaximum(field: number) : number
  getMaximum(field: number) : number
  getMinimalDaysInFirstWeek() : number
  getMinimum(field: number) : number
  getRepeatedWallTimeOption() : number
  getSkippedWallTimeOption() : number
  /** @since API 36 */ getTemporalMonthCode() : string
  getTime() : java_util_Date
  getTimeInMillis() : number
  getTimeZone() : TimeZone
  getType() : string
  getWeekData() : Calendar_WeekData
  hashCode() : number
  /** @since API 36 */ inTemporalLeapYear() : boolean
  isEquivalentTo(other: Calendar) : boolean
  isLenient() : boolean
  isSet(field: number) : boolean
  isWeekend() : boolean
  isWeekend(date: java_util_Date) : boolean
  roll(field: number, up: boolean) : void
  roll(field: number, amount: number) : void
  set(field: number, value: number) : void
  set(year: number, month: number, date: number) : void
  set(year: number, month: number, date: number, hour: number, minute: number) : void
  set(year: number, month: number, date: number, hour: number, minute: number, second: number) : void
  setFirstDayOfWeek(value: number) : void
  setLenient(lenient: boolean) : void
  setMinimalDaysInFirstWeek(value: number) : void
  setRepeatedWallTimeOption(option: number) : void
  setSkippedWallTimeOption(option: number) : void
  /** @since API 36 */ setTemporalMonthCode(temporalMonth: string) : void
  setTime(date: java_util_Date) : void
  setTimeInMillis(millis: number) : void
  setTimeZone(value: TimeZone) : void
  setWeekData(wdata: Calendar_WeekData) : Calendar
  toString() : string
  static getAvailableLocales() : java_util_Locale[]
  static getInstance() : Calendar
  static getInstance(zone: TimeZone) : Calendar
  static getInstance(zone: TimeZone, locale: ULocale) : Calendar
  static getInstance(zone: TimeZone, aLocale: java_util_Locale) : Calendar
  static getInstance(locale: ULocale) : Calendar
  static getInstance(aLocale: java_util_Locale) : Calendar
  static getKeywordValuesForLocale(key: string, locale: ULocale, commonlyUsed: boolean) : string[]
  static getWeekDataForRegion(region: string) : Calendar_WeekData
  static readonly AM: 0
  static readonly AM_PM: 9
  static readonly APRIL: 3
  static readonly AUGUST: 7
  static readonly DATE: 5
  static readonly DAY_OF_MONTH: 5
  static readonly DAY_OF_WEEK: 7
  static readonly DAY_OF_WEEK_IN_MONTH: 8
  static readonly DAY_OF_YEAR: 6
  static readonly DECEMBER: 11
  static readonly DOW_LOCAL: 18
  static readonly DST_OFFSET: 16
  static readonly ERA: 0
  static readonly EXTENDED_YEAR: 19
  static readonly FEBRUARY: 1
  static readonly FRIDAY: 6
  static readonly HOUR: 10
  static readonly HOUR_OF_DAY: 11
  static readonly IS_LEAP_MONTH: 22
  static readonly JANUARY: 0
  static readonly JULIAN_DAY: 20
  static readonly JULY: 6
  static readonly JUNE: 5
  static readonly MARCH: 2
  static readonly MAY: 4
  static readonly MILLISECOND: 14
  static readonly MILLISECONDS_IN_DAY: 21
  static readonly MINUTE: 12
  static readonly MONDAY: 2
  static readonly MONTH: 2
  static readonly NOVEMBER: 10
  static readonly OCTOBER: 9
  static /** @since API 36 */ readonly ORDINAL_MONTH: 23
  static readonly PM: 1
  static readonly SATURDAY: 7
  static readonly SECOND: 13
  static readonly SEPTEMBER: 8
  static readonly SUNDAY: 1
  static readonly THURSDAY: 5
  static readonly TUESDAY: 3
  static readonly UNDECIMBER: 12
  static readonly WALLTIME_FIRST: 1
  static readonly WALLTIME_LAST: 0
  static readonly WALLTIME_NEXT_VALID: 2
  static readonly WEDNESDAY: 4
  static readonly WEEK_OF_MONTH: 4
  static readonly WEEK_OF_YEAR: 3
  static readonly YEAR: 1
  static readonly YEAR_WOY: 17
  static readonly ZONE_OFFSET: 15
}
/** @since API 24 */ export declare class Calendar_WeekData extends java_lang_Object {
  constructor(fdow: number, mdifw: number, weekendOnset: number, weekendOnsetMillis: number, weekendCease: number, weekendCeaseMillis: number)
  equals(other: unknown) : boolean
  equals(obj: unknown) : boolean
  hashCode() : number
  toString() : string
  readonly firstDayOfWeek: number
  readonly minimalDaysInFirstWeek: number
  readonly weekendCease: number
  readonly weekendCeaseMillis: number
  readonly weekendOnset: number
  readonly weekendOnsetMillis: number
}
/** @since API 24 */ export declare class ChineseCalendar extends Calendar {
  constructor()
  constructor(zone: TimeZone)
  constructor(zone: TimeZone, locale: ULocale)
  constructor(zone: TimeZone, aLocale: java_util_Locale)
  constructor(locale: ULocale)
  constructor(year: number, month: number, isLeapMonth: number, date: number)
  constructor(era: number, year: number, month: number, isLeapMonth: number, date: number)
  constructor(year: number, month: number, isLeapMonth: number, date: number, hour: number, minute: number, second: number)
  constructor(era: number, year: number, month: number, isLeapMonth: number, date: number, hour: number, minute: number, second: number)
  constructor(date: java_util_Date)
  constructor(aLocale: java_util_Locale)
  add(field: number, amount: number) : void
  compareTo(that: Calendar) : number
  compareTo(o: Calendar) : number
  equals(obj: unknown) : boolean
  getActualMaximum(field: number) : number
  getTemporalMonthCode() : string
  getType() : string
  hashCode() : number
  inTemporalLeapYear() : boolean
  roll(field: number, amount: number) : void
  roll(field: number, up: boolean) : void
  setTemporalMonthCode(temporalMonth: string) : void
  toString() : string
}
/** @since API 24 */ export declare class CopticCalendar extends Calendar {
  constructor()
  constructor(zone: TimeZone)
  constructor(zone: TimeZone, locale: ULocale)
  constructor(zone: TimeZone, aLocale: java_util_Locale)
  constructor(locale: ULocale)
  constructor(year: number, month: number, date: number)
  constructor(year: number, month: number, date: number, hour: number, minute: number, second: number)
  constructor(date: java_util_Date)
  constructor(aLocale: java_util_Locale)
  compareTo(that: Calendar) : number
  compareTo(o: Calendar) : number
  equals(obj: unknown) : boolean
  getTemporalMonthCode() : string
  getType() : string
  hashCode() : number
  setTemporalMonthCode(temporalMonth: string) : void
  toString() : string
  static readonly AMSHIR: 5
  static readonly BABA: 1
  static readonly BARAMHAT: 6
  static readonly BARAMOUDA: 7
  static readonly BASHANS: 8
  static readonly EPEP: 10
  static readonly HATOR: 2
  static readonly KIAHK: 3
  static readonly MESRA: 11
  static readonly NASIE: 12
  static readonly PAONA: 9
  static readonly TOBA: 4
  static readonly TOUT: 0
}
/** @since API 24 */ export declare class Currency extends MeasureUnit {
  protected constructor()
  equals(rhs: unknown) : boolean
  equals(obj: unknown) : boolean
  getCurrencyCode() : string
  getDefaultFractionDigits() : number
  getDefaultFractionDigits(Usage: Currency_CurrencyUsage) : number
  getDisplayName() : string
  getDisplayName(locale: java_util_Locale) : string
  getName(locale: ULocale, nameStyle: number, isChoiceFormat: boolean[]) : string
  getName(locale: ULocale, nameStyle: number, pluralCount: string, isChoiceFormat: boolean[]) : string
  getName(locale: java_util_Locale, nameStyle: number, isChoiceFormat: boolean[]) : string
  getName(locale: java_util_Locale, nameStyle: number, pluralCount: string, isChoiceFormat: boolean[]) : string
  getNumericCode() : number
  g
```

### Core Architecture Module: `packages/one/types/packages/one/native/android/sdk/types/android.renderscript.d.ts`
```
// generated by native/android/sdk-generator/generate.ts; do not edit
import type { Context as android_content_Context } from "./android.content.js"
import type { Resources as android_content_res_Resources } from "./android.content.res.js"
import type { Bitmap as android_graphics_Bitmap } from "./android.graphics.js"
import type { Surface as android_view_Surface } from "./android.view.js"
import type { Enum as java_lang_Enum, Object as java_lang_Object, RuntimeException as java_lang_RuntimeException } from "./java.lang.js"
import type { ByteBuffer as java_nio_ByteBuffer } from "./java.nio.js"
type $Implement<T> = T | Partial<T>
/** @since API 11 @deprecated */ export declare class Allocation extends BaseObj {
  protected constructor()
  /** @since API 14 @deprecated */ copy1DRangeFrom(off: number, count: number, data: Allocation, dataOff: number) : void
  /** @deprecated */ copy1DRangeFrom(off: number, count: number, d: number[]) : void
  /** @since API 21 @deprecated */ copy1DRangeFrom(off: number, count: number, array: unknown) : void
  /** @deprecated */ copy1DRangeFromUnchecked(off: number, count: number, d: number[]) : void
  /** @since API 21 @deprecated */ copy1DRangeFromUnchecked(off: number, count: number, array: unknown) : void
  /** @since API 23 @deprecated */ copy1DRangeTo(off: number, count: number, d: number[]) : void
  /** @since API 23 @deprecated */ copy1DRangeTo(off: number, count: number, array: unknown) : void
  /** @since API 23 @deprecated */ copy1DRangeToUnchecked(off: number, count: number, d: number[]) : void
  /** @since API 23 @deprecated */ copy1DRangeToUnchecked(off: number, count: number, array: unknown) : void
  /** @deprecated */ copy2DRangeFrom(xoff: number, yoff: number, data: android_graphics_Bitmap) : void
  /** @since API 14 @deprecated */ copy2DRangeFrom(xoff: number, yoff: number, w: number, h: number, data: Allocation, dataXoff: number, dataYoff: number) : void
  /** @deprecated */ copy2DRangeFrom(xoff: number, yoff: number, w: number, h: number, data: number[]) : void
  /** @since API 21 @deprecated */ copy2DRangeFrom(xoff: number, yoff: number, w: number, h: number, array: unknown) : void
  /** @since API 23 @deprecated */ copy2DRangeTo(xoff: number, yoff: number, w: number, h: number, data: number[]) : void
  /** @since API 23 @deprecated */ copy2DRangeTo(xoff: number, yoff: number, w: number, h: number, array: unknown) : void
  /** @since API 23 @deprecated */ copy3DRangeFrom(xoff: number, yoff: number, zoff: number, w: number, h: number, d: number, data: Allocation, dataXoff: number, dataYoff: number, dataZoff: number) : void
  /** @since API 23 @deprecated */ copy3DRangeFrom(xoff: number, yoff: number, zoff: number, w: number, h: number, d: number, array: unknown) : void
  /** @since API 23 @deprecated */ copy3DRangeTo(xoff: number, yoff: number, zoff: number, w: number, h: number, d: number, array: unknown) : void
  /** @deprecated */ copyFrom(b: android_graphics_Bitmap) : void
  /** @since API 18 @deprecated */ copyFrom(a: Allocation) : void
  /** @deprecated */ copyFrom(d: BaseObj[]) : void
  /** @deprecated */ copyFrom(d: number[]) : void
  /** @since API 21 @deprecated */ copyFrom(array: unknown) : void
  /** @deprecated */ copyFromUnchecked(d: number[]) : void
  /** @since API 21 @deprecated */ copyFromUnchecked(array: unknown) : void
  /** @deprecated */ copyTo(b: android_graphics_Bitmap) : void
  /** @deprecated */ copyTo(d: number[]) : void
  /** @since API 21 @deprecated */ copyTo(array: unknown) : void
  /** @deprecated */ destroy() : void
  equals(obj: unknown) : boolean
  /** @deprecated */ generateMipmaps() : void
  /** @since API 24 @deprecated */ getByteBuffer() : java_nio_ByteBuffer
  /** @since API 16 @deprecated */ getBytesSize() : number
  /** @since API 16 @deprecated */ getElement() : Element
  /** @since API 24 @deprecated */ getStride() : number
  /** @since API 16 @deprecated */ getSurface() : android_view_Surface
  /** @since API 24 @deprecated */ getTimeStamp() : number
  /** @deprecated */ getType() : Type
  /** @since API 16 @deprecated */ getUsage() : number
  hashCode() : number
  /** @since API 16 @deprecated */ ioReceive() : void
  /** @since API 16 @deprecated */ ioSend() : void
  /** @deprecated */ resize(dimX: number) : void
  /** @since API 23 @deprecated */ setAutoPadding(useAutoPadding: boolean) : void
  /** @deprecated */ setFromFieldPacker(xoff: number, fp: FieldPacker) : void
  /** @deprecated */ setFromFieldPacker(xoff: number, component_number: number, fp: FieldPacker) : void
  /** @since API 23 @deprecated */ setFromFieldPacker(xoff: number, yoff: number, zoff: number, component_number: number, fp: FieldPacker) : void
  /** @since API 19 @deprecated */ setOnBufferAvailableListener(callback: $Implement<Allocation_OnBufferAvailableListener> | ((a: Allocation) => void)) : void
  /** @since API 16 @deprecated */ setSurface(sur: android_view_Surface) : void
  /** @deprecated */ syncAll(srcLocation: number) : void
  /** @since API 24 @deprecated */ static createAllocations(rs: RenderScript, t: Type, usage: number, numAlloc: number) : Allocation[]
  /** @deprecated */ static createCubemapFromBitmap(rs: RenderScript, b: android_graphics_Bitmap) : Allocation
  /** @deprecated */ static createCubemapFromBitmap(rs: RenderScript, b: android_graphics_Bitmap, mips: Allocation_MipmapControl, usage: number) : Allocation
  /** @deprecated */ static createCubemapFromCubeFaces(rs: RenderScript, xpos: android_graphics_Bitmap, xneg: android_graphics_Bitmap, ypos: android_graphics_Bitmap, yneg: android_graphics_Bitmap, zpos: android_graphics_Bitmap, zneg: android_graphics_Bitmap) : Allocation
  /** @deprecated */ static createCubemapFromCubeFaces(rs: RenderScript, xpos: android_graphics_Bitmap, xneg: android_graphics_Bitmap, ypos: android_graphics_Bitmap, yneg: android_graphics_Bitmap, zpos: android_graphics_Bitmap, zneg: android_graphics_Bitmap, mips: Allocation_MipmapControl, usage: number) : Allocation
  /** @deprecated */ static createFromBitmap(rs: RenderScript, b: android_graphics_Bitmap) : Allocation
  /** @deprecated */ static createFromBitmap(rs: RenderScript, b: android_graphics_Bitmap, mips: Allocation_MipmapControl, usage: number) : Allocation
  /** @deprecated */ static createFromBitmapResource(rs: RenderScript, res: android_content_res_Resources, id: number) : Allocation
  /** @deprecated */ static createFromBitmapResource(rs: RenderScript, res: android_content_res_Resources, id: number, mips: Allocation_MipmapControl, usage: number) : Allocation
  /** @deprecated */ static createFromString(rs: RenderScript, str: string, usage: number) : Allocation
  /** @deprecated */ static createSized(rs: RenderScript, e: Element, count: number) : Allocation
  /** @deprecated */ static createSized(rs: RenderScript, e: Element, count: number, usage: number) : Allocation
  /** @deprecated */ static createTyped(rs: RenderScript, type: Type) : Allocation
  /** @deprecated */ static createTyped(rs: RenderScript, type: Type, mips: Allocation_MipmapControl, usage: number) : Allocation
  /** @deprecated */ static createTyped(rs: RenderScript, type: Type, usage: number) : Allocation
  static /** @deprecated */ readonly USAGE_GRAPHICS_CONSTANTS: 8
  static /** @since API 14 @deprecated */ readonly USAGE_GRAPHICS_RENDER_TARGET: 16
  static /** @deprecated */ readonly USAGE_GRAPHICS_TEXTURE: 2
  static /** @deprecated */ readonly USAGE_GRAPHICS_VERTEX: 4
  static /** @since API 16 @deprecated */ readonly USAGE_IO_INPUT: 32
  static /** @since API 16 @deprecated */ readonly USAGE_IO_OUTPUT: 64
  static /** @deprecated */ readonly USAGE_SCRIPT: 1
  static /** @since API 18 @deprecated */ readonly USAGE_SHARED: 128
}
/** @since API 11 @deprecated */ export declare class Allocation_MipmapControl extends java_lang_Enum<Allocation_MipmapControl> {
  protected constructor()
  compareTo(o: Allocation_MipmapControl) : number
  equals(other: unknown) : boolean
  equals(obj: unknown) : boolean
  hashCode() : number
  toString() : string
  static readonly MIPMAP_FULL: Allocation_MipmapControl
  static readonly MIPMAP_NONE: Allocation_MipmapControl
  static readonly MIPMAP_ON_SYNC_TO_TEXTURE: Allocation_MipmapControl
}
/** @since API 19 @deprecated */ export interface Allocation_OnBufferAvailableListener extends java_lang_Object {
  /** @deprecated */ onBufferAvailable(a: Allocation) : void
}
export declare const Allocation_OnBufferAvailableListener: {
  [Symbol.hasInstance](value: unknown): value is Allocation_OnBufferAvailableListener
}
/** @since API 11 @deprecated */ export declare class AllocationAdapter extends Allocation {
  protected constructor()
  destroy() : void
  equals(obj: unknown) : boolean
  hashCode() : number
  /** @deprecated */ resize(dimX: number) : void
  /** @deprecated */ setFace(cf: Type_CubemapFace) : void
  /** @deprecated */ setLOD(lod: number) : void
  /** @since API 23 @deprecated */ setX(x: number) : void
  /** @deprecated */ setY(y: number) : void
  /** @deprecated */ setZ(z: number) : void
  /** @since API 14 @deprecated */ static create1D(rs: RenderScript, a: Allocation) : AllocationAdapter
  /** @deprecated */ static create2D(rs: RenderScript, a: Allocation) : AllocationAdapter
  /** @since API 23 @deprecated */ static createTyped(rs: RenderScript, a: Allocation, t: Type) : AllocationAdapter
  static createTyped(rs: RenderScript, type: Type) : Allocation
  static createTyped(rs: RenderScript, type: Type, mips: Allocation_MipmapControl, usage: number) : Allocation
  static createTyped(rs: RenderScript, type: Type, usage: number) : Allocation
}
/** @since API 11 @deprecated */ export declare class BaseObj extends java_lang_Object {
  protected constructor()
  /** @deprecated */ destroy() : void
  /** @deprecated */ equals(obj: unknown) : boolean
  /** @since API 14 @deprecated */ getName() : string
  /** @deprecated */ hashCode() : number
  /** @deprecated */ setName(name: string) : void
}
/** @since API 11 @deprecated */ export de
```

### Core Architecture Module: `packages/one/types/packages/one/native/android/sdk/types/android.text.util.d.ts`
```
// generated by native/android/sdk-generator/generate.ts; do not edit
import type { Spannable as android_text_Spannable } from "./android.text.js"
import type { URLSpan as android_text_style_URLSpan } from "./android.text.style.js"
import type { TextView as android_widget_TextView } from "./android.widget.js"
import type { CharSequence as java_lang_CharSequence, Object as java_lang_Object } from "./java.lang.js"
import type { Collection as java_util_Collection } from "./java.util.js"
import type { Function as java_util_function_Function } from "./java.util.function.js"
import type { Matcher as java_util_regex_Matcher, Pattern as java_util_regex_Pattern } from "./java.util.regex.js"
type $Implement<T> = T | Partial<T>
export declare class Linkify extends java_lang_Object {
  constructor()
  static addLinks(text: $Implement<android_text_Spannable>, mask: number) : boolean
  /** @since API 29 */ static addLinks(text: $Implement<android_text_Spannable>, mask: number, urlSpanFactory: $Implement<java_util_function_Function<string, android_text_style_URLSpan>> | ((t: string) => android_text_style_URLSpan)) : boolean
  static addLinks(text: $Implement<android_text_Spannable>, pattern: java_util_regex_Pattern, scheme: string) : boolean
  static addLinks(spannable: $Implement<android_text_Spannable>, pattern: java_util_regex_Pattern, scheme: string, matchFilter: $Implement<Linkify_MatchFilter> | ((s: string | java_lang_CharSequence, start: number, end: number) => boolean), transformFilter: $Implement<Linkify_TransformFilter> | ((match: java_util_regex_Matcher, url: string) => string)) : boolean
  /** @since API 24 */ static addLinks(spannable: $Implement<android_text_Spannable>, pattern: java_util_regex_Pattern, defaultScheme: string, schemes: string[], matchFilter: $Implement<Linkify_MatchFilter> | ((s: string | java_lang_CharSequence, start: number, end: number) => boolean), transformFilter: $Implement<Linkify_TransformFilter> | ((match: java_util_regex_Matcher, url: string) => string)) : boolean
  /** @since API 29 */ static addLinks(spannable: $Implement<android_text_Spannable>, pattern: java_util_regex_Pattern, defaultScheme: string, schemes: string[], matchFilter: $Implement<Linkify_MatchFilter> | ((s: string | java_lang_CharSequence, start: number, end: number) => boolean), transformFilter: $Implement<Linkify_TransformFilter> | ((match: java_util_regex_Matcher, url: string) => string), urlSpanFactory: $Implement<java_util_function_Function<string, android_text_style_URLSpan>> | ((t: string) => android_text_style_URLSpan)) : boolean
  static addLinks(text: android_widget_TextView, mask: number) : boolean
  static addLinks(text: android_widget_TextView, pattern: java_util_regex_Pattern, scheme: string) : void
  static addLinks(text: android_widget_TextView, pattern: java_util_regex_Pattern, scheme: string, matchFilter: $Implement<Linkify_MatchFilter> | ((s: string | java_lang_CharSequence, start: number, end: number) => boolean), transformFilter: $Implement<Linkify_TransformFilter> | ((match: java_util_regex_Matcher, url: string) => string)) : void
  /** @since API 24 */ static addLinks(text: android_widget_TextView, pattern: java_util_regex_Pattern, defaultScheme: string, schemes: string[], matchFilter: $Implement<Linkify_MatchFilter> | ((s: string | java_lang_CharSequence, start: number, end: number) => boolean), transformFilter: $Implement<Linkify_TransformFilter> | ((match: java_util_regex_Matcher, url: string) => string)) : void
  static /** @deprecated */ readonly ALL: 15
  static readonly EMAIL_ADDRESSES: 2
  static /** @deprecated */ readonly MAP_ADDRESSES: 8
  static readonly PHONE_NUMBERS: 4
  static readonly WEB_URLS: 1
  static readonly sPhoneNumberMatchFilter: Linkify_MatchFilter
  static readonly sPhoneNumberTransformFilter: Linkify_TransformFilter
  static readonly sUrlMatchFilter: Linkify_MatchFilter
}
export interface Linkify_MatchFilter extends java_lang_Object {
  acceptMatch(s: string | java_lang_CharSequence, start: number, end: number) : boolean
}
export declare const Linkify_MatchFilter: {
  [Symbol.hasInstance](value: unknown): value is Linkify_MatchFilter
}
export interface Linkify_TransformFilter extends java_lang_Object {
  transformUrl(match: java_util_regex_Matcher, url: string) : string
}
export declare const Linkify_TransformFilter: {
  [Symbol.hasInstance](value: unknown): value is Linkify_TransformFilter
}
export declare class Rfc822Token extends java_lang_Object {
  constructor(name: string, address: string, comment: string)
  equals(o: unknown) : boolean
  equals(obj: unknown) : boolean
  getAddress() : string | null
  getComment() : string | null
  getName() : string | null
  hashCode() : number
  setAddress(address: string) : void
  setComment(comment: string) : void
  setName(name: string) : void
  toString() : string
  static quoteComment(comment: string) : string
  static quoteName(name: string) : string
  static quoteNameIfNecessary(name: string) : string
}
export declare class Rfc822Tokenizer extends java_lang_Object {
  constructor()
  findTokenEnd(text: string | java_lang_CharSequence, cursor: number) : number
  findTokenStart(text: string | java_lang_CharSequence, cursor: number) : number
  terminateToken(text: string | java_lang_CharSequence) : string
  static tokenize(text: string | java_lang_CharSequence) : Rfc822Token[]
  /** @since API 8 */ static tokenize(text: string | java_lang_CharSequence, out: $Implement<java_util_Collection<Rfc822Token>>) : void
}

```

### Core Architecture Module: `packages/one/types/packages/one/native/android/sdk/types/android.util.d.ts`
```
// generated by native/android/sdk-generator/generate.ts; do not edit
import type { Parcel as android_os_Parcel, Parcelable_Creator as android_os_Parcelable_Creator } from "./android.os.js"
import type { BufferedReader as java_io_BufferedReader, File as java_io_File, FileInputStream as java_io_FileInputStream, FileOutputStream as java_io_FileOutputStream, FilterInputStream as java_io_FilterInputStream, FilterOutputStream as java_io_FilterOutputStream, IOException as java_io_IOException, InputStream as java_io_InputStream, OutputStream as java_io_OutputStream, PrintStream as java_io_PrintStream, PrintWriter as java_io_PrintWriter, Reader as java_io_Reader, Writer as java_io_Writer } from "./java.io.js"
import type { Class as java_lang_Class, Enum as java_lang_Enum, Exception as java_lang_Exception, Number as java_lang_Number, Object as java_lang_Object, RuntimeException as java_lang_RuntimeException, StringBuilder as java_lang_StringBuilder, Throwable as java_lang_Throwable } from "./java.lang.js"
import type { LocalTime as java_time_LocalTime } from "./java.time.js"
import type { Collection as java_util_Collection, Iterator as java_util_Iterator, List as java_util_List, Map as java_util_Map, Map_Entry as java_util_Map_Entry, Set as java_util_Set, Spliterator as java_util_Spliterator, TimeZone as java_util_TimeZone } from "./java.util.js"
import type { BiConsumer as java_util_function_BiConsumer, BiFunction as java_util_function_BiFunction, Consumer as java_util_function_Consumer, Function as java_util_function_Function, IntFunction as java_util_function_IntFunction, Predicate as java_util_function_Predicate } from "./java.util.function.js"
import type { Matcher as java_util_regex_Matcher, Pattern as java_util_regex_Pattern } from "./java.util.regex.js"
import type { Stream as java_util_stream_Stream } from "./java.util.stream.js"
import type { ContentHandler as org_xml_sax_ContentHandler } from "./org.xml.sax.js"
import type { XmlPullParser as org_xmlpull_v1_XmlPullParser, XmlSerializer as org_xmlpull_v1_XmlSerializer } from "./org.xmlpull.v1.js"
type $Implement<T> = T | Partial<T>
export declare class AndroidException extends java_lang_Exception {
  constructor()
  constructor(cause: java_lang_Exception)
  constructor(name: string)
  /** @since API 11 */ constructor(name: string, cause: java_lang_Throwable)
  toString() : string
}
export declare class AndroidRuntimeException extends java_lang_RuntimeException {
  constructor()
  constructor(cause: java_lang_Exception)
  constructor(name: string)
  /** @since API 11 */ constructor(name: string, cause: java_lang_Throwable)
  toString() : string
}
/** @since API 19 */ export declare class ArrayMap<K = any, V = any> extends java_lang_Object {
  constructor()
  constructor(map: ArrayMap<K, V>)
  constructor(capacity: number)
  clear() : void
  compute(key: K, remappingFunction: $Implement<java_util_function_BiFunction<any, any, V>> | ((t: any, u: any) => V)) : V | null
  computeIfAbsent(key: K, mappingFunction: $Implement<java_util_function_Function<any, V>> | ((t: any) => V)) : V | null
  computeIfPresent(key: K, remappingFunction: $Implement<java_util_function_BiFunction<any, any, V>> | ((t: any, u: any) => V)) : V | null
  containsAll(collection: $Implement<java_util_Collection<any>>) : boolean
  containsKey(key: unknown) : boolean
  containsValue(value: unknown) : boolean
  ensureCapacity(minimumCapacity: number) : void
  entrySet() : java_util_Set<java_util_Map_Entry<K, V>>
  equals(object: unknown) : boolean
  equals(obj: unknown) : boolean
  equals(o: unknown) : boolean
  forEach(action: $Implement<java_util_function_BiConsumer<any, any>> | ((t: any, u: any) => void)) : void
  get(key: unknown) : V
  get(key: unknown) : V | null
  getOrDefault(key: unknown, defaultValue: V) : V | null
  hashCode() : number
  /** @since API 21 */ indexOfKey(key: unknown) : number
  /** @since API 29 */ indexOfValue(value: unknown) : number
  isEmpty() : boolean
  keyAt(index: number) : K
  keySet() : java_util_Set<K>
  merge(key: K, value: V, remappingFunction: $Implement<java_util_function_BiFunction<any, any, V>> | ((t: any, u: any) => V)) : V | null
  put(key: K, value: V) : V
  put(key: K, value: V) : V | null
  putAll(array: ArrayMap<K, V>) : void
  putAll(map: $Implement<java_util_Map<K, V>>) : void
  putAll(m: $Implement<java_util_Map<K, V>>) : void
  putIfAbsent(key: K, value: V) : V | null
  remove(key: unknown) : V
  remove(key: unknown) : V | null
  remove(key: unknown, value: unknown) : boolean
  removeAll(collection: $Implement<java_util_Collection<any>>) : boolean
  removeAt(index: number) : V
  replace(key: K, value: V) : V | null
  replace(key: K, oldValue: V, newValue: V) : boolean
  replaceAll(function_: $Implement<java_util_function_BiFunction<any, any, V>> | ((t: any, u: any) => V)) : void
  retainAll(collection: $Implement<java_util_Collection<any>>) : boolean
  setValueAt(index: number, value: V) : V
  size() : number
  toString() : string
  valueAt(index: number) : V
  values() : java_util_Collection<V>
}
/** @since API 23 */ export declare class ArraySet<E = any> extends java_lang_Object {
  constructor()
  constructor(set: ArraySet<E>)
  /** @since API 30 */ constructor(array: E[])
  constructor(capacity: number)
  /** @since API 29 */ constructor(set: $Implement<java_util_Collection<E>>)
  add(value: E) : boolean
  add(e: E) : boolean
  addAll(array: ArraySet<E>) : void
  addAll(collection: $Implement<java_util_Collection<E>>) : boolean
  addAll(c: $Implement<java_util_Collection<E>>) : boolean
  clear() : void
  contains(key: unknown) : boolean
  contains(o: unknown) : boolean
  containsAll(collection: $Implement<java_util_Collection<any>>) : boolean
  containsAll(c: $Implement<java_util_Collection<any>>) : boolean
  ensureCapacity(minimumCapacity: number) : void
  equals(object: unknown) : boolean
  equals(obj: unknown) : boolean
  equals(o: unknown) : boolean
  forEach(action: $Implement<java_util_function_Consumer<any>> | ((t: any) => void)) : void
  hashCode() : number
  indexOf(key: unknown) : number
  isEmpty() : boolean
  iterator() : java_util_Iterator<E>
  parallelStream() : java_util_stream_Stream<E>
  remove(object: unknown) : boolean
  remove(o: unknown) : boolean
  removeAll(array: ArraySet<E>) : boolean
  removeAll(collection: $Implement<java_util_Collection<any>>) : boolean
  removeAll(c: $Implement<java_util_Collection<any>>) : boolean
  removeAt(index: number) : E
  removeIf(filter: $Implement<java_util_function_Predicate<any>> | ((t: any) => boolean)) : boolean
  retainAll(collection: $Implement<java_util_Collection<any>>) : boolean
  retainAll(c: $Implement<java_util_Collection<any>>) : boolean
  size() : number
  spliterator() : java_util_Spliterator<E>
  stream() : java_util_stream_Stream<E>
  toArray() : any[]
  toArray<T = any>(array: T[]) : T[]
  toArray<T = any>(generator: $Implement<java_util_function_IntFunction<T[]>> | ((value: number) => T[])) : T[]
  toArray<T = any>(a: T[]) : T[]
  toString() : string
  valueAt(index: number) : E
}
/** @since API 17 */ export declare class AtomicFile extends java_lang_Object {
  constructor(baseName: java_io_File)
  delete() : void
  failWrite(str: java_io_FileOutputStream) : void
  finishWrite(str: java_io_FileOutputStream) : void
  getBaseFile() : java_io_File
  /** @since API 31 */ getLastModifiedTime() : number
  openRead() : java_io_FileInputStream
  readFully() : number[]
  startWrite() : java_io_FileOutputStream
  toString() : string
}
export interface AttributeSet extends java_lang_Object {
  getAttributeBooleanValue(index: number, defaultValue: boolean) : boolean
  getAttributeBooleanValue(namespace: string, attribute: string, defaultValue: boolean) : boolean
  getAttributeCount() : number
  getAttributeFloatValue(index: number, defaultValue: number) : number
  getAttributeFloatValue(namespace: string, attribute: string, defaultValue: number) : number
  getAttributeIntValue(index: number, defaultValue: number) : number
  getAttributeIntValue(namespace: string, attribute: string, defaultValue: number) : number
  getAttributeListValue(index: number, options: string[], defaultValue: number) : number
  getAttributeListValue(namespace: string, attribute: string, options: string[], defaultValue: number) : number
  getAttributeName(index: number) : string
  getAttributeNameResource(index: number) : number
  /** @since API 28 */ getAttributeNamespace(index: number) : string
  getAttributeResourceValue(index: number, defaultValue: number) : number
  getAttributeResourceValue(namespace: string, attribute: string, defaultValue: number) : number
  getAttributeUnsignedIntValue(index: number, defaultValue: number) : number
  getAttributeUnsignedIntValue(namespace: string, attribute: string, defaultValue: number) : number
  getAttributeValue(index: number) : string
  getAttributeValue(namespace: string, name: string) : string
  getClassAttribute() : string
  getIdAttribute() : string
  getIdAttributeResourceValue(defaultValue: number) : number
  getPositionDescription() : string
  getStyleAttribute() : number
}
export declare const AttributeSet: {
  [Symbol.hasInstance](value: unknown): value is AttributeSet
}
/** @since API 8 */ export declare class Base64 extends java_lang_Object {
  protected constructor()
  static decode(input: number[], flags: number) : number[]
  static decode(input: number[], offset: number, len: number, flags: number) : number[]
  static decode(str: string, flags: number) : number[]
  static encode(input: number[], flags: number) : number[]
  static encode(input: number[], offset: number, len: number, flags: number) : number[]
  static encodeToString(input: number[], flags: number) : string
  static encodeToString(input: number[], offset: number, len: number, flags: number) : string
  static readonly CRLF: 4
  static readonly DEFAULT: 0
  static readonly NO_CLOSE: 16
  static readonly NO_PADDING: 1
  static readonly NO_WRAP: 2
  static readonly URL_SAFE: 8
}
/** @s
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #587** (2026-02-09): **HMR failes to reload when running on Expo Go mobile**
  *Symptoms*: ### Current Behavior  When running on Expo Go mobile, the HMR picks a few changes and closes connection when theres a syntax error.  ### Expected Behavior  The HMR should respond to file changes and not terminate the `one dev` process  ### One Version  ```markdown 1.1.506 ```  ### Platform (Web, iOS, Android)  ```markdown iOS ```  ### Reproduction  ```markdown 1. Create a new project using `bunx one` 2. Select Minimal TamaGUI template 3. Run `bun install` 4. Run `bun run dev` 5. Enter qr to open expo go on mobile 6. start to make changes to codebase 7. after a few seconds the process in the terminal terminates ```  ### System Info  ```markdown System:     OS: macOS 26.0     CPU: (12) arm64 Apple M4 Pro     Memory: 88.77 MB / 24.00 GB     Shell: 5.9 - /bin/zsh   Binaries:     Node: 22.14.0 - ~/.nvm/versions/node/v22.14.0/bin/node     npm: 10.9.2 - ~/.nvm/versions/node/v22.14.0/bin/npm     pnpm: 10.7.1 - ~/.bun/bin/pnpm     bun: 1.2.17 - ~/.bun/bin/bun   Browsers:     Safari: 26.0   npmPackages:     @biomejs/biome: 1.9.4 => 1.9.4      @react-native-community/cli: 19.0.0 => 19.0.0      @tamagui/animations-css: ^1.132.9 => 1.132.11      @tamagui/animations-moti: ^1.132.9 => 1.132.11      @tamagui/colors: ^1.132.9 => 1.132.11      @tamagui/config: ^1.132.9 => 1.132.11      @tamagui/image-next: ^1.132.9 => 1.132.11      @tamagui/lucide-icons: ^1.132.9 => 1.132.11      @tamagui/react-native-media-driver: ^1.132.9 => 1.132.11      @tamagui/shorthands: ^1.132.9 => 1.132.11      @tamag
  **Post-Mortem & Fix Analysis**:
  > Thanks for the detailed report. A few clarifying questions:  1. What is the exact error message when the process terminates? Any stack trace in the terminal? 2. Does the web HMR work correctly, or is it only the native/Expo Go HMR that fails? 3. Does this happen with any file change, or specifically when there's a syntax error? 4. If you fix the syntax error and save again, does HMR recover or does it stay disconnected?  This information will help narrow down whether it's a WebSocket connection issue, a Metro bundler issue, or something specific to the error recovery flow.

- **Issue #530** (2026-10-15): **SSR CSS Nativewind doesn't render class names**
  *Symptoms*: ### Current Behavior  When using SSR / SSG with Nativewind setup (fresh from `npx one`) the classnames are not rendered for element. The dynamic elements render their classnames properly (both dynamically changing the page on client and using SPA mode).  ### Expected Behavior  Have classnames rendered properly with Nativewind on SSR / SSG  ### One Version  ```markdown 1.1.479 ```  ### Platform (Web, iOS, Android)  ```markdown Web ```  ### Reproduction  ```markdown https://github.com/luixo/one-classname-bug ```  ### System Info  ```markdown  ```
  **Post-Mortem & Fix Analysis**:
  > The reproduction repository (https://github.com/luixo/one-classname-bug) appears to no longer be available (returns 404).  Could you provide an updated reproduction or more details about the issue? Specifically: 1. Is this happening with Nativewind specifically, or any Tailwind CSS setup? 2. What does the rendered HTML look like in SSR vs client? 3. What Nativewind version and configuration are you using?  Without a reproduction, it's difficult to determine if this is a One framework issue or a Nativewind SSR configuration issue.
  > The linked reproduction repo (https://github.com/luixo/one-classname-bug) appears to be unavailable (404). Could you please provide an updated reproduction or more details about the setup?  In the meantime, if this is still an issue, here are some things to try: - Ensure the nativewind babel preset is properly configured - Check if the CSS is being extracted correctly in the build output - Verify the `contentSrc` in tailwind.config includes your app routes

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

### Incident Patch 1: `7013f577` (2026-12-16)
**Commit Message**: fix(site): rebuild the Tidekeep demo on One 3.10.0

The live demo was built before the latest gameplay changes in examples/tidekeep. build-demos.ts also failed after the 3.10.0 export dropped the unused key-art.webp; the site's hero images are committed separately, so the copy is removed.

Team-Machine-Session: p353638
Team-Machine-Model: claude-opus-5-5

**File**: `site/public/demos/tidekeep/c/12890zf7.js` (removed, +0/-2)
```diff
@@ -1,2 +0,0 @@
-import{Ut,_r,P,wn,b,se,Ne,Ie,Pr,Ye,Ae,An,Ti,Rr,It,ge,Ur,Mn,Kn,K,Cn,Bt}from"/demos/tidekeep/c/client-awamr04r.js";import{Xe,Xn}from"/demos/tidekeep/c/545yzrj6.js";var Z=Ut;var le=function(t){return Z.H.useMemoCache(t)};function tt(t,e){return t?`${t.pattern}:${e??""}`:"/:"}function j(t,e,a,r){let i=(a?It(t,a,e,r):[]).map((s)=>{let{href:u,params:c}=s.entry.location,g=s.chain[s.depth];return{key:String(s.key),name:s.name,path:u,params:c,state:s.depth<s.chain.length-1?j(t,s.entry,g,s.key):void 0}});if(!a){let s=t.entries.indexOf(e);for(let u of t.entries.slice(0,s+1))i.push({key:String(u.key),name:(u.location.match?.route.pattern??u.location.pathname).slice(1)||"index",path:u.location.href,params:u.location.params})}let p=a?Ti(t.routes,a):[...new Set(t.routes.map((s)=>s.pattern.slice(1)||"index"))];return{key:tt(a,r),type:"stack",stale:!1,index:Math.max(0,i.length-1),routeNames:p,routes:i}}var B=new WeakMap;function k(t){let e=B.get(t);if(e)return e;let a=t.entries[t.index],r=a.location.match?.route.layouts[0],i=j(t,a,r);return B.set(t,i),i}function E(t,e){let a=t.getSnapshot();if(e.source!==void 0&&!a.entries.some((o,l)=>l<=a.index&&String(o.key)===e.source))return;let r=t.entry(),i=r.location.match?.route.layouts??[],p=0,s;if(e.target){let o=k(a);for(;o&&o.key!==e.target;){let l=o.routes[o.index];s=l?Number(l.key):void 0,o=l?.state,p++}if(!o)return}let u=i[p];if(e.type==="GO_BACK")return t.back();if(e.type==="POP"||e.type==="POP_TO_TOP"){if(!u)return e.type==="POP"?t.dismiss(e.payload?.count):t.dismissAll();let o=It(a,u,r,s),l=e.type==="POP"&&e.target&&e.source?o.findIndex((R)=>String(R.key)===e.source):o.length-1,S=Math.max(0,Math.trunc(e.payload?.count??1)),w=e.type==="POP_TO_TOP"?0:Math.max(0,l-S),O=o[w];if(!O||w>=l)return;let A=a.entries.indexOf(O.entry);return A>=0?t.dismiss(a.index-A):void 0}if(e.type==="SET_PARAMS")return t.setParams(e.payload?.params);if(e.type==="REPLACE_PARAMS"){let{href:o,hash:l}=r.location,S=o.split(/[?#]/,1)[0]+l;return t.replaceCurrent(Ne(S,e.payload?.params))}let c=e.payload;if(!c||!["NAVIGATE","PUSH","REPLACE","JUMP_TO"].includes(e.type))return;if(e.type==="NAVIGATE"&&c.pop&&c.name&&u){let o=It(a,u,r,s).findLast((S)=>{if(S.name!==c.name)return!1;let w=S.chain[S.depth],O=S.entry.location.match;return w.segments.every((A)=>{if(!("name"in A))return!0;let R=c.params?.[A.name],T=O?.params[A.name];return R===void 0||(Array.isArray(R)?Array.isArray(T)&&T.length===R.length&&R.every((Q,X)=>Q===T[X]):R===T)})}),l=o?a.entries.indexOf(o.entry):-1;if(l>=0&&l<a.index)return t.dismiss(a.index-l)}let g={...r.location.match?.params,...c.params},n=c.path??(c.name&&Rr(a.routes,u,g).get(c.name));if(!n)return;let m=e.type==="REPLACE"?t.replace:e.type==="PUSH"?t.push:t.navigate;if(c.path)return m({pathname:n,params:c.params});let f=t.resolve(n),h=f?.match?.params??{},d=Object.fromEntries(Object.entries(c.params??{}).filter(([o])=>!Object.hasOwn(h,o)));if(e.type==="NAVIGATE"&&f?.match){let{location:o}=r;if(f.match.route===o.match?.route&&f.pathname===o.pathname){let l=c.merge?{...Ie(o.search),...d}:d;return t.replaceCurrent(Ne(n+o.hash,l))}}return m(Ne(n,d))}function N(t){return"navigation"in t?t:t.activate(Xn)}function C(){return K&&N(K)}function gt(){return N(Ye())}function ot(){let t=P(Pr),e=t&&ge(t);return se(e?.subscribeValidation??Y,e?.getValidationState??L,e?.getValidationState??(()=>G))}function y(){if(!K)throw Error("One routing requires a mounted Root");return N(K).navigation}var x={get current(){return K?x:null},isReady:()=>!!K,getRootState:()=>K&&k(N(K).navigation.getSnapshot()),canGoBack:()=>C()?.navigation.canGoBack()??!1,goBack:()=>C()?.navigation.back(),dispatch:(t)=>K&&E(N(K).navigation,t)};function V(t,e){return t.subscribe(()=>e(k(t.getSnapshot())))}var v={push:(...t)=>y().push(...t),replace:(...t)=>y().replace(...t),navigate:(...t)=>y().navigate(...t),back:()=>y().back(),canGoBack:()=>C()?.navigation.canGoBack()??!1,canDismiss:()=>C()?.navigation.canDismiss()??!1,dismiss:(t)=>y().dismiss(t),dismissAll:()=>y().dismissAll(),clearHistory:()=>y().clearHistory(),setParams:(...t)=>y().setParams(...t),subscribe:(t)=>V(y(),t),onLoadState:(t)=>y().onLoadState(t)};function _(t,e,a){let r=y();return(e==="PUSH"?r.push:e==="REPLACE"?r.replace:r.navigate)(t,a)}var _t={navigationRef:x,navigate:v.navigate,push:v.push,replace:v.replace,goBack:v.back,canGoBack:v.canGoBack,dismiss:v.dismiss,dismissAll:v.dismissAll,canDismiss:v.canDismiss,setParams:v.setParams,subscribeToStore:Cn,subscribeToCommit:ct,subscribeToRootState:v.subscribe,subscribeToLoadingState:v.onLoadState,get rootState(){return x.getRootState()},get routeInfo(){return H()},rootStateSnapshot:x.getRootState,routeInfoSnapshot:H,snapshot:z,useOneRouter:ut,useStoreRootState:st,useStoreRouteInfo:it,getValidationState:L,subscribeToValidationState:Y,useValidationState:ot,preloadRoute(t,e=!1){let a=C(),r=a?.navigation.resolve(t);if(r?.match)return a?.preload(r,e)},linkTo:_},D=new WeakMap;function H(){let t=C()?.navigation.entr
```

**File**: `site/public/demos/tidekeep/c/1gabcqhh.js` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+import{Zr,Pr}from"/demos/tidekeep/c/z8jqgcp7.js";export{Zr as ZoomLayer,Pr as ZoomPresentation};
```

**File**: `site/public/demos/tidekeep/c/37cydffe.js` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+import{ee,te}from"/demos/tidekeep/c/client-ebcaxvxw.js";var o=te(function(r,e){e.exports="/demos/tidekeep/c/94b4109ec38a84ef-world-environment.wasm"});var m=ee(o(),1);function t(){return WebAssembly.compileStreaming(fetch(m.default))}export{t as load};
```

**File**: `site/public/demos/tidekeep/c/3ynaqemx.css` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+@property --one-hit-slop{syntax:"<length>+";inherits:false;initial-value:0}@property --one-hit-slop-top{syntax:"<length>";inherits:false;initial-value:0}@property --one-hit-slop-right{syntax:"<length>";inherits:false;initial-value:0}@property --one-hit-slop-bottom{syntax:"<length>";inherits:false;initial-value:0}@property --one-hit-slop-left{syntax:"<length>";inherits:false;initial-value:0}:where(.one-hit-slop):not(img):not(:where(input,textarea,select,video,audio,canvas,svg,iframe,embed,object)):after{content:"";position:absolute;--one-hit-slop-top:inherit;--one-hit-slop-right:inherit;--one-hit-slop-bottom:inherit;--one-hit-slop-left:inherit;--_one-hit-top:max(0px,var(--one-hit-slop-top));--_one-hit-right:max(0px,var(--one-hit-slop-right));--_one-hit-bottom:max(0px,var(--one-hit-slop-bottom));--_one-hit-left:max(0px,var(--one-hit-slop-left));top:calc(-1*var(--_one-hit-top));right:calc(-1*var(--_one-hit-right));bottom:calc(-1*var(--_one-hit-bottom));left:calc(-1*var(--_one-hit-left));clip-path:polygon(evenodd,0 0,100% 0,100% 100%,0 100%,0 0,var(--_one-hit-left)var(--_one-hit-top),var(--_one-hit-left)calc(100% - var(--_one-hit-bottom)),calc(100% - var(--_one-hit-right))calc(100% - var(--_one-hit-bottom)),calc(100% - var(--_one-hit-right))var(--_one-hit-top),var(--_one-hit-left)var(--_one-hit-top))}:root{--ink:#fff8ea;--ink-muted:#fff8eaa3;--ink-faint:#fff8ea66;--lamp:#ffd27a;--lamp-deep:#f2a93b;--lamp-ink:#2a1c08;--night-glass:#090e1e94;--night-glass-strong:#070b18c7;--hairline:#ffffff1f;--danger:#ff8f7d}.screen{position:absolute;overflow:hidden;color:var(--ink);user-select:none;background-color:#070c1a;font-family:system-ui,-apple-system,BlinkMacSystemFont,Segoe UI,Roboto,Noto Sans,Ubuntu,Cantarell,Helvetica Neue;top:0;bottom:0;left:0;right:0}.glass{background-color:var(--night-glass);backdrop-filter:blur(20px)saturate(1.5);border:1px solid var(--hairline);box-shadow:0 10px 30px #00000047}.top{position:absolute;top:calc(env(safe-area-inset-top) + 10px);display:flex;align-items:flex-start;gap:8px;left:12px;right:12px}.status{display:flex;border-radius:26px;flex:0 480px;align-items:center;gap:16px;min-width:0;height:52px;margin-right:auto;padding:0 18px}.night{display:flex;flex-direction:column;flex:1;gap:5px;min-width:0}.night-title{overflow:hidden;white-space:nowrap;font-size:15px;font-weight:600;line-height:18px}.night-title-count{color:var(--ink-muted);font-weight:500}@media (max-width:400px){.status{gap:12px;padding:0 14px}.night-title-count{display:none}}.track{overflow:hidden;background-color:#ffffff24;border-radius:2px;height:4px}.track-fill{background-color:var(--lamp);border-radius:2px;height:4px;transition:width .3s ease-out}.stat{display:flex;font-variant-numeric:tabular-nums;white-space:nowrap;align-items:center;gap:7px;font-size:17px;font-weight:600;line-height:22px}.stat-hurt{color:var(--danger)}.stat-hit{animation:.45s ease-out hit}.lamp-icon{background-color:#fff1c9;border-radius:4px;width:8px;height:14px;box-shadow:0 0 8px 3px #ffc45ccc}.coin-icon{background-color:var(--lamp-deep);border:2.5px solid var(--lamp);box-sizing:border-box;border-radius:7px;width:14px;height:14px}.round{display:flex;color:var(--ink);font-variant-numeric:tabular-nums;border-radius:26px;flex-shrink:0;justify-content:center;align-items:center;width:52px;height:52px;padding:0;font-family:system-ui,-apple-system,BlinkMacSystemFont,Segoe UI,Roboto,Noto Sans,Ubuntu,Cantarell,Helvetica Neue;font-size:16px;font-weight:600}.round,.slot,.action,.cta,.card-button,.tide{cursor:pointer}.round:active,.slot:active,.action:active,.cta:active{scale:.96}.pause-icon{display:flex;gap:5px}.pause-bar{background-color:var(--ink);border-radius:2px;width:4px;height:16px}.bottom{position:absolute;left:12px;right:12px;bottom:calc(env(safe-area-inset-bottom) + 12px);display:flex;flex-direction:column;align-items:center;gap:10px}.column{width:100%;max-width:460px}.cta{display:flex;background-color:var(--lamp);color:var(--lamp-ink);border:none;border-radius:28px;justify-content:center;align-items:center;width:100%;max-width:460px;height:56px;transition:opacity .35s ease-out,translate .35s ease-out;font-family:system-ui,-apple-system,BlinkMacSystemFont,Segoe UI,Roboto,Noto Sans,Ubuntu,Cantarell,Helvetica Neue;font-size:17px;font-weight:600;box-shadow:0 0 28px #ffc45c73,0 8px 20px #0000004d}.cta-hidden{opacity:0;pointer-events:none;translate:0 12px}.dock{display:flex;border-radius:28px;gap:4px;width:100%;max-width:460px;padding:6px}.slot{display:flex;color:var(--ink);background-color:#0000;border:none;border-radius:22px;flex-direction:column;flex:1;justify-content:center;align-items:center;gap:2px;min-width:0;height:104px;padding:0;transition:background-color .2s ease-out;font-family:system-ui,-apple-system,BlinkMacSystemFont,Segoe UI,Roboto,Noto Sans,Ubuntu,Cantarell,Helvetica Neue}.slot-selected{background-color:#ffd27a33}.slot-art{width:56px;height:56px;transition:opacity .2s ease-out}.slot-name{white-space:nowrap;font-size:13px;
```

**File**: `site/public/demos/tidekeep/c/43mvz9r3.js` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+import{ee,te}from"/demos/tidekeep/c/client-ebcaxvxw.js";var o=te(function(t,e){e.exports="/demos/tidekeep/c/27d9857d4031f1d8-world-animation.wasm"});var m=ee(o(),1);function r(){return WebAssembly.compileStreaming(fetch(m.default))}export{r as load};
```

**File**: `site/public/demos/tidekeep/c/4mdep0mk.js` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+import{gn,br}from"/demos/tidekeep/c/fmarh958.js";export{gn as materialTextures,br as textureShader};
```

**File**: `site/public/demos/tidekeep/c/4rjbrtx0.js` (removed, +0/-1)
```diff
@@ -1 +0,0 @@
-import{Me,q,u,ce,ee,vt,G,Z,Tr,sr}from"/demos/tidekeep/c/dw7hg8x0.js";var T=new ce("clip",(e)=>e.byteLength),F=new ce("skeleton",(e)=>e.byteLength),W=[1,0,0,0,0,1,0,0,0,0,1,0,0,0,0,1];function U(e,f,c){for(let s=f;s<f+c;s++)if(!Number.isFinite(e[s]))throw RangeError("animation values must be finite")}function j({nodes:e,joints:f,inverseBindMatrices:c}){let s=e.length,i=f??e.map((t,n)=>n);if(!s||!i.length||i.length>65536||c&&c.length!==i.length*16)throw RangeError("invalid animation skeleton");let m=new Uint32Array(3+s*12+i.length*17),o=new Float32Array(m.buffer);m.set([2,s,i.length]);let a=3,g=new Uint8Array(s),p=[];for(let t=0;t<s;t++){let n=t;for(;n!==-1&&g[n]!==2;){if(!Number.isInteger(n)||n<0||n>=s||g[n]===1)throw RangeError("invalid animation skeleton hierarchy");p.push(n),g[n]=1,n=e[n].parent??-1}for(;p.length;){let h=p.pop(),{parent:y,translation:A,rotation:d,scale:x}=e[h];m.set([h,y??4294967295],a),o.set(A??[0,0,0],a+2),o.set(d??[0,0,0,1],a+5),o.set(x??[1,1,1],a+9),U(o,a+2,10),a+=12,g[h]=2}}for(let t=0;t<i.length;t++){let n=i[t];if(!Number.isInteger(n)||n<0||n>=s)throw RangeError("invalid animation joint");m[a]=n;for(let h=0;h<16;h++)o[a+1+h]=c?.[t*16+h]??W[h];U(o,a+1,16),a+=17}return m}var E={type:"f32"},S=u({skeleton:q},{},"Animation.Skin"),R=u({clip:q,time:E,speed:E,weight:E,loop:Me,playing:Me},{speed:1,weight:1,loop:!0,playing:!0},"Animation.Player"),b=u({to:q,duration:E,elapsed:E},{},"Animation.Blend"),B=new WeakMap;function P(){Z.late.add(_)}var I=8,C=3,z=4294967295,H=1048575,J=new Uint32Array;function _(e){let f=e.nativeWorld;if(!f)return;let c=e.dense(R),s=e.dense(S),i=B.get(e);if(!c.length&&!s.length&&!i)return;if(!i){let r=new Uint32Array(2);i={ready:!1,time:e.time,activeAssets:new Map,resolved:new Map,controllers:new Map,players:[],words:r,floats:new Float32Array(r.buffer)},B.set(e,i);let v=i,w=()=>{v.ready=!0,v.time=e.time;let k=Z.animated??=new WeakSet;k.has(e)||(k.add(e),vt(G)),e.requestRender()},l=f(6,0);l?l.then(w,(k)=>console.error("one/game animation failed to load",k)):w()}if(!i.ready)return;let{activeAssets:m,resolved:o,controllers:a,players:g}=i;o.clear(),a.clear(),g.length=0;let p=2+c.length*I+s.length*C;i.words.length<p&&(i.words=new Uint32Array(p*2),i.floats=new Float32Array(i.words.buffer));let{words:t,floats:n}=i,h=(r,v)=>{if(!r)return 0;let w=o.get(r);if(w!==void 0)return w;let l=ee(r)?.kind===v.kind?v.resolve(r):void 0;return o.set(r,l?.id??0),l?(o.set(l.id,l.id),m.get(l.id)!==l.record.version&&(f(4,l.id,l.value),m.set(l.id,l.record.version)),l.id):0},y=e.columns(R,"read"),A=e.columns(b,"read"),d=2;for(let r of c){if(e.dying[r])continue;let v=e.idOf(r),w=e.has(v,b);a.set(v,g.length),g.push(v),t[d]=h(y.clip[r],T),t[d+1]=w?h(A.to[r],T):0,n[d+2]=y.time[r],n[d+3]=y.speed[r],n[d+4]=y.weight[r],t[d+5]=y.playing[r]|y.loop[r]<<1,n[d+6]=w?A.duration[r]:0,n[d+7]=w?A.elapsed[r]:0,d+=I}t[0]=g.length,t[1]=0;let x=e.columns(S,"read");for(let r of s){if(e.dying[r])continue;let v=h(x.skeleton[r],F);if(!v)continue;let w=e.idOf(r),l=w;for(;l&&!a.has(l);)l=e.parent(l);t[d]=w,t[d+1]=v,t[d+2]=a.get(l)??z,d+=C,t[1]++}for(let r of m.keys())o.get(r)!==r&&(f(4,r,J),m.delete(r));let O=e.paused?0:Math.max(0,e.time-i.time);f(5,O,t.subarray(0,d)),i.time=e.time,d=2;let M=!1;for(let r of g){let v=r&H,w=t[d+5];if(M||=(w&1)!==0,y.time[v]!==n[d+2]||e.has(r,b)){let l=e.entity(r),k=l.get(R);if(k.time=n[d+2],l.has(b)){let N=l.get(b);w&2?(k.clip=N.to,e.remove(r,b)):N.elapsed=n[d+7]}}d+=I}M&&!e.paused&&e.speed>0&&e.requestRender(),!c.length&&!s.length&&B.delete(e)}function L(e,f){return P(),F.register(j(e),f)}var D={LINEAR:"linear",STEP:"step",CUBICSPLINE:"cubicSpline"};function pe(e,f){let{gltf:c,read:s}=sr(e),i=typeof f=="number"?c.animations?.[f]:c.animations?.find(({name:o})=>o===f);if(!i)throw RangeError(`glTF animation ${f} does not exist`);let m=[];for(let{sampler:o,target:a}of i.channels){let{node:g,path:p}=a;if(g===void 0||p==="weights")continue;let t=i.samplers[o],n=D[t.interpolation??"LINEAR"],h=s(t.input),y=s(t.output);if(!c.nodes[g]||!n||h.width!==1||h.componentType!==5126||y.width!==(p==="rotation"?4:3))throw Error("invalid glTF animation");m.push({node:g,path:p,times:h.values,values:y.values,interpolation:n})}return m}function me({gltf:e,read:f},c){let s=[];for(let[m,o]of e.nodes.entries())for(let a of o.children??[])s[a]=m;let i=e.nodes.map((m,o)=>{let{position:a,rotation:g,scale:p}=Tr(m);return{parent:s[o],translation:a,rotation:g,scale:p}});return(m)=>{let o=e.skins?.[m];if(!o)throw Error("invalid glTF skin index");let a;if(o.inverseBindMatrices!==void 0){let p=f(o.inverseBindMatrices),t=o.joints.length*16;if(p.width!==16||p.componentType!==5126||p.values.length<t)throw Error("invalid glTF inverse bind matrices");a=p.values.subarray(0,t)}let g=L({nodes:i,joints:o.joints,inverseBindMatrices:a},{pool:c});return{id:g,bundle:S({skeleton:g}),vertices(p){let t=f(p.JOINTS_0),n=f(p.WEIGHTS_0);if(t.width!==4||n.width!==4||t.values.length!==n.values.length||t.normalized||![5121,5123].incl
```

**File**: `site/public/demos/tidekeep/c/5p4tsgm6.js` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+import{xr,ve,Sr,g,x,re,T,j,gt,Er,y,m,M,u,X,on,be,we,r,c,cn,fn,dn,vt,Qr,bt,Rr,mn}from"/demos/tidekeep/c/client-ebcaxvxw.js";import{Be}from"/demos/tidekeep/c/7yq7y69v.js";import{Q,De,er,tr}from"/demos/tidekeep/c/j3f4c9c6.js";var Ie=g(!1),ae=g(void 0),Fe=g(void 0);var z=g(null),ie={unmount:0,pause:1,keep:2},Le=new Map,R=new Map;globalThis.peachMemoryWarning=()=>{for(let[e,t]of[...R])R.delete(e),t()};function Oe(e){let t=T(z),i=Er(),l=t?.request;return y(()=>{if(l&&e)return l(i,e)},[l,i,e]),{hidden:t?.hidden??!1}}function Ae(e,t){let i=T(z),[l,d]=u(Le),n=re((v,S)=>(d((C)=>C.get(v)===S?C:new Map(C).set(v,S)),()=>d((C)=>{if(!C.has(v))return C;let k=new Map(C);return k.delete(v),k})),[]),a;for(let v of l.values())(!a||ie[v]>ie[a])&&(a=v);Oe(e?void 0:a);let p=a??t,[s,o]=u(null),[f,b]=u(!1);e&&s===null&&o(p),!e&&s!==null&&o(null),!e&&f&&b(!1);let h=e?s??p:p;return y(()=>{if(!e||h!=="pause"||f)return;let v=Symbol();return R.set(v,()=>b(!0)),()=>{R.delete(v)}},[e,h,f]),{value:m(()=>({hidden:e||(i?.hidden??!1),request:n}),[e,i?.hidden,n]),mode:h,mounted:!e||h!=="unmount"&&!f}}function se({hidden:e,inactive:t="pause",children:i}){let{value:l,mode:d,mounted:n}=Ae(e,t);return r(z,{value:l,children:r(xr,{mode:e&&d==="pause"?"hidden":"visible",children:n&&r("div",{style:{display:e&&d==="keep"?"none":"contents"},children:i})})})}var Pe=g(void 0);function W(e){if(!(!e||e==="card"||e==="push"))return e==="sheet"||e==="formSheet"||e==="pageSheet"?"sheet":"modal"}function oe({screen:e,dismiss:t}){let i=T(Pe),l=W(e.options.presentation),d=l&&i?.[l],[n,a]=u(!1);return j(()=>a(!0),[]),d?r(d,{open:n,onOpenChange:(p)=>{p||t()},options:e.options,screen:e,children:e.element}):e.element}function O(e){if(e===null||typeof e!="object")return;if(!Array.isArray(e))return e;let t={};for(let i of e)Object.assign(t,O(i));return t}function G(e){return null}function le(e){return null}function de(e){return null}function ce(e){return null}function Ke(e){return null}function A(e){return null}var P=Object.assign(Ke,{Title:ce,Left:G,Right:le,BackButton:de,SearchBar:A});function ue(e,t){let{children:i,hidden:l,blurEffect:d}=t;if(l)return{...e,headerShown:!1};let n=O(t.style),a=O(t.largeStyle),p={...e,headerShown:!0};return d!==void 0&&(p.headerBlurEffect=d),n&&"backgroundColor"in n&&n.backgroundColor!==void 0&&(p.headerStyle={backgroundColor:n.backgroundColor},n.backgroundColor==="transparent"&&(p.headerTransparent=!0)),n&&"shadowColor"in n&&(p.headerShadowVisible=n.shadowColor!=="transparent"),a&&"backgroundColor"in a&&a.backgroundColor!==void 0&&(p.headerLargeStyle={backgroundColor:a.backgroundColor}),a&&"shadowColor"in a&&(p.headerLargeTitleShadowVisible=a.shadowColor!=="transparent"),ve.forEach(i,(s)=>{if(x(s)&&s.type===A){p.headerSearchBarOptions=s.props;return}if(x(s)&&(s.type===G||s.type===le)){s.props.asChild&&(p[s.type===G?"headerLeft":"headerRight"]=()=>s.props.children);return}if(x(s)&&s.type===de){let{children:b,style:h,src:v,withMenu:S,displayMode:C,hidden:k}=s.props;p.headerBackTitle=b,p.headerBackTitleStyle=h,p.headerBackIcon=v?{type:"image",source:v}:void 0,p.headerBackButtonMenuEnabled=S,p.headerBackButtonDisplayMode=C,p.headerBackVisible=k===void 0?void 0:!k;return}if(!x(s)||s.type!==ce)return;let o=O(s.props.style),f=O(s.props.largeStyle);if(s.props.children!==void 0&&(p.title=s.props.children),s.props.large!==void 0&&(p.headerLargeTitleEnabled=s.props.large),s.props.large&&(p.headerTransparent=!0),o){let{textAlign:b,...h}="textAlign"in o?o:{...o,textAlign:void 0};b!==void 0&&(p.headerTitleAlign=b),Object.keys(h).length&&(p.headerTitleStyle=h)}f&&(p.headerLargeTitleStyle=f)}),p}var Re=g(null);function pe(e){return null}function Z(e){return null}function N(e){return null}function fe(e){return null}function ye(e){return null}function he(e){return null}function me(e){return null}function ge(e){return null}function Ne(e){return null}function H({children:e,icon:t,image:i,iconRenderingMode:l}){let d,n,a,p=[];ve.forEach(e,(f)=>{typeof f=="string"||typeof f=="number"?p.push(f):x(f)&&f.type===ye?d??=f.props.children:x(f)&&f.type===he?n??=f.props:x(f)&&f.type===me&&(a??=f.props)});let s=i??(typeof t=="string"?void 0:t),o=n??(typeof t=="string"?{sf:t}:s&&{src:s,renderingMode:l});return{label:d??p.join(""),icon:o,badge:a}}function V(e){if(e)return"sf"in e?{type:"sfSymbol",name:e.sf}:("xcasset"in e)?{type:"xcasset",name:e.xcasset,renderingMode:e.renderingMode}:{type:"image",source:e.src,renderingMode:e.renderingMode}}function ke(e){return ve.toArray(e).flatMap((t)=>{if(x(t)&&t.type===N&&!t.props.hidden){let{label:d,icon:n}=H(t.props);return[{type:"submenu",label:t.props.title??d,icon:V(n),destructive:t.props.destructive,inline:t.props.inline,layout:t.props.palette?"palette":void 0,items:ke(t.props.children)}]}if(!x(t)||t.type!==fe)return[];let{label:i,icon:l}=H(t.props);return[{type:"action",label:i,icon:V(l),onClick:()=>t.props.onClick?.(),state:t.props.isOn?"on":void 0,disabled:t.props.disabled,destructive:t.props.destructive,hid
```

---

### Incident Patch 2: `932660a6` (2026-12-16)
**Commit Message**: Merge pull request #1404 from onejs/oss-fixer/one-2026-12-15

fix(site): rebuild the Tidekeep demo on One 3.10.0

**File**: `site/public/demos/tidekeep/c/12890zf7.js` (removed, +0/-2)
```diff
@@ -1,2 +0,0 @@
-import{Ut,_r,P,wn,b,se,Ne,Ie,Pr,Ye,Ae,An,Ti,Rr,It,ge,Ur,Mn,Kn,K,Cn,Bt}from"/demos/tidekeep/c/client-awamr04r.js";import{Xe,Xn}from"/demos/tidekeep/c/545yzrj6.js";var Z=Ut;var le=function(t){return Z.H.useMemoCache(t)};function tt(t,e){return t?`${t.pattern}:${e??""}`:"/:"}function j(t,e,a,r){let i=(a?It(t,a,e,r):[]).map((s)=>{let{href:u,params:c}=s.entry.location,g=s.chain[s.depth];return{key:String(s.key),name:s.name,path:u,params:c,state:s.depth<s.chain.length-1?j(t,s.entry,g,s.key):void 0}});if(!a){let s=t.entries.indexOf(e);for(let u of t.entries.slice(0,s+1))i.push({key:String(u.key),name:(u.location.match?.route.pattern??u.location.pathname).slice(1)||"index",path:u.location.href,params:u.location.params})}let p=a?Ti(t.routes,a):[...new Set(t.routes.map((s)=>s.pattern.slice(1)||"index"))];return{key:tt(a,r),type:"stack",stale:!1,index:Math.max(0,i.length-1),routeNames:p,routes:i}}var B=new WeakMap;function k(t){let e=B.get(t);if(e)return e;let a=t.entries[t.index],r=a.location.match?.route.layouts[0],i=j(t,a,r);return B.set(t,i),i}function E(t,e){let a=t.getSnapshot();if(e.source!==void 0&&!a.entries.some((o,l)=>l<=a.index&&String(o.key)===e.source))return;let r=t.entry(),i=r.location.match?.route.layouts??[],p=0,s;if(e.target){let o=k(a);for(;o&&o.key!==e.target;){let l=o.routes[o.index];s=l?Number(l.key):void 0,o=l?.state,p++}if(!o)return}let u=i[p];if(e.type==="GO_BACK")return t.back();if(e.type==="POP"||e.type==="POP_TO_TOP"){if(!u)return e.type==="POP"?t.dismiss(e.payload?.count):t.dismissAll();let o=It(a,u,r,s),l=e.type==="POP"&&e.target&&e.source?o.findIndex((R)=>String(R.key)===e.source):o.length-1,S=Math.max(0,Math.trunc(e.payload?.count??1)),w=e.type==="POP_TO_TOP"?0:Math.max(0,l-S),O=o[w];if(!O||w>=l)return;let A=a.entries.indexOf(O.entry);return A>=0?t.dismiss(a.index-A):void 0}if(e.type==="SET_PARAMS")return t.setParams(e.payload?.params);if(e.type==="REPLACE_PARAMS"){let{href:o,hash:l}=r.location,S=o.split(/[?#]/,1)[0]+l;return t.replaceCurrent(Ne(S,e.payload?.params))}let c=e.payload;if(!c||!["NAVIGATE","PUSH","REPLACE","JUMP_TO"].includes(e.type))return;if(e.type==="NAVIGATE"&&c.pop&&c.name&&u){let o=It(a,u,r,s).findLast((S)=>{if(S.name!==c.name)return!1;let w=S.chain[S.depth],O=S.entry.location.match;return w.segments.every((A)=>{if(!("name"in A))return!0;let R=c.params?.[A.name],T=O?.params[A.name];return R===void 0||(Array.isArray(R)?Array.isArray(T)&&T.length===R.length&&R.every((Q,X)=>Q===T[X]):R===T)})}),l=o?a.entries.indexOf(o.entry):-1;if(l>=0&&l<a.index)return t.dismiss(a.index-l)}let g={...r.location.match?.params,...c.params},n=c.path??(c.name&&Rr(a.routes,u,g).get(c.name));if(!n)return;let m=e.type==="REPLACE"?t.replace:e.type==="PUSH"?t.push:t.navigate;if(c.path)return m({pathname:n,params:c.params});let f=t.resolve(n),h=f?.match?.params??{},d=Object.fromEntries(Object.entries(c.params??{}).filter(([o])=>!Object.hasOwn(h,o)));if(e.type==="NAVIGATE"&&f?.match){let{location:o}=r;if(f.match.route===o.match?.route&&f.pathname===o.pathname){let l=c.merge?{...Ie(o.search),...d}:d;return t.replaceCurrent(Ne(n+o.hash,l))}}return m(Ne(n,d))}function N(t){return"navigation"in t?t:t.activate(Xn)}function C(){return K&&N(K)}function gt(){return N(Ye())}function ot(){let t=P(Pr),e=t&&ge(t);return se(e?.subscribeValidation??Y,e?.getValidationState??L,e?.getValidationState??(()=>G))}function y(){if(!K)throw Error("One routing requires a mounted Root");return N(K).navigation}var x={get current(){return K?x:null},isReady:()=>!!K,getRootState:()=>K&&k(N(K).navigation.getSnapshot()),canGoBack:()=>C()?.navigation.canGoBack()??!1,goBack:()=>C()?.navigation.back(),dispatch:(t)=>K&&E(N(K).navigation,t)};function V(t,e){return t.subscribe(()=>e(k(t.getSnapshot())))}var v={push:(...t)=>y().push(...t),replace:(...t)=>y().replace(...t),navigate:(...t)=>y().navigate(...t),back:()=>y().back(),canGoBack:()=>C()?.navigation.canGoBack()??!1,canDismiss:()=>C()?.navigation.canDismiss()??!1,dismiss:(t)=>y().dismiss(t),dismissAll:()=>y().dismissAll(),clearHistory:()=>y().clearHistory(),setParams:(...t)=>y().setParams(...t),subscribe:(t)=>V(y(),t),onLoadState:(t)=>y().onLoadState(t)};function _(t,e,a){let r=y();return(e==="PUSH"?r.push:e==="REPLACE"?r.replace:r.navigate)(t,a)}var _t={navigationRef:x,navigate:v.navigate,push:v.push,replace:v.replace,goBack:v.back,canGoBack:v.canGoBack,dismiss:v.dismiss,dismissAll:v.dismissAll,canDismiss:v.canDismiss,setParams:v.setParams,subscribeToStore:Cn,subscribeToCommit:ct,subscribeToRootState:v.subscribe,subscribeToLoadingState:v.onLoadState,get rootState(){return x.getRootState()},get routeInfo(){return H()},rootStateSnapshot:x.getRootState,routeInfoSnapshot:H,snapshot:z,useOneRouter:ut,useStoreRootState:st,useStoreRouteInfo:it,getValidationState:L,subscribeToValidationState:Y,useValidationState:ot,preloadRoute(t,e=!1){let a=C(),r=a?.navigation.resolve(t);if(r?.match)return a?.preload(r,e)},linkTo:_},D=new WeakMap;function H(){let t=C()?.navigation.entr
```

**File**: `site/public/demos/tidekeep/c/1gabcqhh.js` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+import{Zr,Pr}from"/demos/tidekeep/c/z8jqgcp7.js";export{Zr as ZoomLayer,Pr as ZoomPresentation};
```

**File**: `site/public/demos/tidekeep/c/37cydffe.js` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+import{ee,te}from"/demos/tidekeep/c/client-ebcaxvxw.js";var o=te(function(r,e){e.exports="/demos/tidekeep/c/94b4109ec38a84ef-world-environment.wasm"});var m=ee(o(),1);function t(){return WebAssembly.compileStreaming(fetch(m.default))}export{t as load};
```

**File**: `site/public/demos/tidekeep/c/3ynaqemx.css` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+@property --one-hit-slop{syntax:"<length>+";inherits:false;initial-value:0}@property --one-hit-slop-top{syntax:"<length>";inherits:false;initial-value:0}@property --one-hit-slop-right{syntax:"<length>";inherits:false;initial-value:0}@property --one-hit-slop-bottom{syntax:"<length>";inherits:false;initial-value:0}@property --one-hit-slop-left{syntax:"<length>";inherits:false;initial-value:0}:where(.one-hit-slop):not(img):not(:where(input,textarea,select,video,audio,canvas,svg,iframe,embed,object)):after{content:"";position:absolute;--one-hit-slop-top:inherit;--one-hit-slop-right:inherit;--one-hit-slop-bottom:inherit;--one-hit-slop-left:inherit;--_one-hit-top:max(0px,var(--one-hit-slop-top));--_one-hit-right:max(0px,var(--one-hit-slop-right));--_one-hit-bottom:max(0px,var(--one-hit-slop-bottom));--_one-hit-left:max(0px,var(--one-hit-slop-left));top:calc(-1*var(--_one-hit-top));right:calc(-1*var(--_one-hit-right));bottom:calc(-1*var(--_one-hit-bottom));left:calc(-1*var(--_one-hit-left));clip-path:polygon(evenodd,0 0,100% 0,100% 100%,0 100%,0 0,var(--_one-hit-left)var(--_one-hit-top),var(--_one-hit-left)calc(100% - var(--_one-hit-bottom)),calc(100% - var(--_one-hit-right))calc(100% - var(--_one-hit-bottom)),calc(100% - var(--_one-hit-right))var(--_one-hit-top),var(--_one-hit-left)var(--_one-hit-top))}:root{--ink:#fff8ea;--ink-muted:#fff8eaa3;--ink-faint:#fff8ea66;--lamp:#ffd27a;--lamp-deep:#f2a93b;--lamp-ink:#2a1c08;--night-glass:#090e1e94;--night-glass-strong:#070b18c7;--hairline:#ffffff1f;--danger:#ff8f7d}.screen{position:absolute;overflow:hidden;color:var(--ink);user-select:none;background-color:#070c1a;font-family:system-ui,-apple-system,BlinkMacSystemFont,Segoe UI,Roboto,Noto Sans,Ubuntu,Cantarell,Helvetica Neue;top:0;bottom:0;left:0;right:0}.glass{background-color:var(--night-glass);backdrop-filter:blur(20px)saturate(1.5);border:1px solid var(--hairline);box-shadow:0 10px 30px #00000047}.top{position:absolute;top:calc(env(safe-area-inset-top) + 10px);display:flex;align-items:flex-start;gap:8px;left:12px;right:12px}.status{display:flex;border-radius:26px;flex:0 480px;align-items:center;gap:16px;min-width:0;height:52px;margin-right:auto;padding:0 18px}.night{display:flex;flex-direction:column;flex:1;gap:5px;min-width:0}.night-title{overflow:hidden;white-space:nowrap;font-size:15px;font-weight:600;line-height:18px}.night-title-count{color:var(--ink-muted);font-weight:500}@media (max-width:400px){.status{gap:12px;padding:0 14px}.night-title-count{display:none}}.track{overflow:hidden;background-color:#ffffff24;border-radius:2px;height:4px}.track-fill{background-color:var(--lamp);border-radius:2px;height:4px;transition:width .3s ease-out}.stat{display:flex;font-variant-numeric:tabular-nums;white-space:nowrap;align-items:center;gap:7px;font-size:17px;font-weight:600;line-height:22px}.stat-hurt{color:var(--danger)}.stat-hit{animation:.45s ease-out hit}.lamp-icon{background-color:#fff1c9;border-radius:4px;width:8px;height:14px;box-shadow:0 0 8px 3px #ffc45ccc}.coin-icon{background-color:var(--lamp-deep);border:2.5px solid var(--lamp);box-sizing:border-box;border-radius:7px;width:14px;height:14px}.round{display:flex;color:var(--ink);font-variant-numeric:tabular-nums;border-radius:26px;flex-shrink:0;justify-content:center;align-items:center;width:52px;height:52px;padding:0;font-family:system-ui,-apple-system,BlinkMacSystemFont,Segoe UI,Roboto,Noto Sans,Ubuntu,Cantarell,Helvetica Neue;font-size:16px;font-weight:600}.round,.slot,.action,.cta,.card-button,.tide{cursor:pointer}.round:active,.slot:active,.action:active,.cta:active{scale:.96}.pause-icon{display:flex;gap:5px}.pause-bar{background-color:var(--ink);border-radius:2px;width:4px;height:16px}.bottom{position:absolute;left:12px;right:12px;bottom:calc(env(safe-area-inset-bottom) + 12px);display:flex;flex-direction:column;align-items:center;gap:10px}.column{width:100%;max-width:460px}.cta{display:flex;background-color:var(--lamp);color:var(--lamp-ink);border:none;border-radius:28px;justify-content:center;align-items:center;width:100%;max-width:460px;height:56px;transition:opacity .35s ease-out,translate .35s ease-out;font-family:system-ui,-apple-system,BlinkMacSystemFont,Segoe UI,Roboto,Noto Sans,Ubuntu,Cantarell,Helvetica Neue;font-size:17px;font-weight:600;box-shadow:0 0 28px #ffc45c73,0 8px 20px #0000004d}.cta-hidden{opacity:0;pointer-events:none;translate:0 12px}.dock{display:flex;border-radius:28px;gap:4px;width:100%;max-width:460px;padding:6px}.slot{display:flex;color:var(--ink);background-color:#0000;border:none;border-radius:22px;flex-direction:column;flex:1;justify-content:center;align-items:center;gap:2px;min-width:0;height:104px;padding:0;transition:background-color .2s ease-out;font-family:system-ui,-apple-system,BlinkMacSystemFont,Segoe UI,Roboto,Noto Sans,Ubuntu,Cantarell,Helvetica Neue}.slot-selected{background-color:#ffd27a33}.slot-art{width:56px;height:56px;transition:opacity .2s ease-out}.slot-name{white-space:nowrap;font-size:13px;
```

**File**: `site/public/demos/tidekeep/c/43mvz9r3.js` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+import{ee,te}from"/demos/tidekeep/c/client-ebcaxvxw.js";var o=te(function(t,e){e.exports="/demos/tidekeep/c/27d9857d4031f1d8-world-animation.wasm"});var m=ee(o(),1);function r(){return WebAssembly.compileStreaming(fetch(m.default))}export{r as load};
```

**File**: `site/public/demos/tidekeep/c/4mdep0mk.js` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+import{gn,br}from"/demos/tidekeep/c/fmarh958.js";export{gn as materialTextures,br as textureShader};
```

**File**: `site/public/demos/tidekeep/c/4rjbrtx0.js` (removed, +0/-1)
```diff
@@ -1 +0,0 @@
-import{Me,q,u,ce,ee,vt,G,Z,Tr,sr}from"/demos/tidekeep/c/dw7hg8x0.js";var T=new ce("clip",(e)=>e.byteLength),F=new ce("skeleton",(e)=>e.byteLength),W=[1,0,0,0,0,1,0,0,0,0,1,0,0,0,0,1];function U(e,f,c){for(let s=f;s<f+c;s++)if(!Number.isFinite(e[s]))throw RangeError("animation values must be finite")}function j({nodes:e,joints:f,inverseBindMatrices:c}){let s=e.length,i=f??e.map((t,n)=>n);if(!s||!i.length||i.length>65536||c&&c.length!==i.length*16)throw RangeError("invalid animation skeleton");let m=new Uint32Array(3+s*12+i.length*17),o=new Float32Array(m.buffer);m.set([2,s,i.length]);let a=3,g=new Uint8Array(s),p=[];for(let t=0;t<s;t++){let n=t;for(;n!==-1&&g[n]!==2;){if(!Number.isInteger(n)||n<0||n>=s||g[n]===1)throw RangeError("invalid animation skeleton hierarchy");p.push(n),g[n]=1,n=e[n].parent??-1}for(;p.length;){let h=p.pop(),{parent:y,translation:A,rotation:d,scale:x}=e[h];m.set([h,y??4294967295],a),o.set(A??[0,0,0],a+2),o.set(d??[0,0,0,1],a+5),o.set(x??[1,1,1],a+9),U(o,a+2,10),a+=12,g[h]=2}}for(let t=0;t<i.length;t++){let n=i[t];if(!Number.isInteger(n)||n<0||n>=s)throw RangeError("invalid animation joint");m[a]=n;for(let h=0;h<16;h++)o[a+1+h]=c?.[t*16+h]??W[h];U(o,a+1,16),a+=17}return m}var E={type:"f32"},S=u({skeleton:q},{},"Animation.Skin"),R=u({clip:q,time:E,speed:E,weight:E,loop:Me,playing:Me},{speed:1,weight:1,loop:!0,playing:!0},"Animation.Player"),b=u({to:q,duration:E,elapsed:E},{},"Animation.Blend"),B=new WeakMap;function P(){Z.late.add(_)}var I=8,C=3,z=4294967295,H=1048575,J=new Uint32Array;function _(e){let f=e.nativeWorld;if(!f)return;let c=e.dense(R),s=e.dense(S),i=B.get(e);if(!c.length&&!s.length&&!i)return;if(!i){let r=new Uint32Array(2);i={ready:!1,time:e.time,activeAssets:new Map,resolved:new Map,controllers:new Map,players:[],words:r,floats:new Float32Array(r.buffer)},B.set(e,i);let v=i,w=()=>{v.ready=!0,v.time=e.time;let k=Z.animated??=new WeakSet;k.has(e)||(k.add(e),vt(G)),e.requestRender()},l=f(6,0);l?l.then(w,(k)=>console.error("one/game animation failed to load",k)):w()}if(!i.ready)return;let{activeAssets:m,resolved:o,controllers:a,players:g}=i;o.clear(),a.clear(),g.length=0;let p=2+c.length*I+s.length*C;i.words.length<p&&(i.words=new Uint32Array(p*2),i.floats=new Float32Array(i.words.buffer));let{words:t,floats:n}=i,h=(r,v)=>{if(!r)return 0;let w=o.get(r);if(w!==void 0)return w;let l=ee(r)?.kind===v.kind?v.resolve(r):void 0;return o.set(r,l?.id??0),l?(o.set(l.id,l.id),m.get(l.id)!==l.record.version&&(f(4,l.id,l.value),m.set(l.id,l.record.version)),l.id):0},y=e.columns(R,"read"),A=e.columns(b,"read"),d=2;for(let r of c){if(e.dying[r])continue;let v=e.idOf(r),w=e.has(v,b);a.set(v,g.length),g.push(v),t[d]=h(y.clip[r],T),t[d+1]=w?h(A.to[r],T):0,n[d+2]=y.time[r],n[d+3]=y.speed[r],n[d+4]=y.weight[r],t[d+5]=y.playing[r]|y.loop[r]<<1,n[d+6]=w?A.duration[r]:0,n[d+7]=w?A.elapsed[r]:0,d+=I}t[0]=g.length,t[1]=0;let x=e.columns(S,"read");for(let r of s){if(e.dying[r])continue;let v=h(x.skeleton[r],F);if(!v)continue;let w=e.idOf(r),l=w;for(;l&&!a.has(l);)l=e.parent(l);t[d]=w,t[d+1]=v,t[d+2]=a.get(l)??z,d+=C,t[1]++}for(let r of m.keys())o.get(r)!==r&&(f(4,r,J),m.delete(r));let O=e.paused?0:Math.max(0,e.time-i.time);f(5,O,t.subarray(0,d)),i.time=e.time,d=2;let M=!1;for(let r of g){let v=r&H,w=t[d+5];if(M||=(w&1)!==0,y.time[v]!==n[d+2]||e.has(r,b)){let l=e.entity(r),k=l.get(R);if(k.time=n[d+2],l.has(b)){let N=l.get(b);w&2?(k.clip=N.to,e.remove(r,b)):N.elapsed=n[d+7]}}d+=I}M&&!e.paused&&e.speed>0&&e.requestRender(),!c.length&&!s.length&&B.delete(e)}function L(e,f){return P(),F.register(j(e),f)}var D={LINEAR:"linear",STEP:"step",CUBICSPLINE:"cubicSpline"};function pe(e,f){let{gltf:c,read:s}=sr(e),i=typeof f=="number"?c.animations?.[f]:c.animations?.find(({name:o})=>o===f);if(!i)throw RangeError(`glTF animation ${f} does not exist`);let m=[];for(let{sampler:o,target:a}of i.channels){let{node:g,path:p}=a;if(g===void 0||p==="weights")continue;let t=i.samplers[o],n=D[t.interpolation??"LINEAR"],h=s(t.input),y=s(t.output);if(!c.nodes[g]||!n||h.width!==1||h.componentType!==5126||y.width!==(p==="rotation"?4:3))throw Error("invalid glTF animation");m.push({node:g,path:p,times:h.values,values:y.values,interpolation:n})}return m}function me({gltf:e,read:f},c){let s=[];for(let[m,o]of e.nodes.entries())for(let a of o.children??[])s[a]=m;let i=e.nodes.map((m,o)=>{let{position:a,rotation:g,scale:p}=Tr(m);return{parent:s[o],translation:a,rotation:g,scale:p}});return(m)=>{let o=e.skins?.[m];if(!o)throw Error("invalid glTF skin index");let a;if(o.inverseBindMatrices!==void 0){let p=f(o.inverseBindMatrices),t=o.joints.length*16;if(p.width!==16||p.componentType!==5126||p.values.length<t)throw Error("invalid glTF inverse bind matrices");a=p.values.subarray(0,t)}let g=L({nodes:i,joints:o.joints,inverseBindMatrices:a},{pool:c});return{id:g,bundle:S({skeleton:g}),vertices(p){let t=f(p.JOINTS_0),n=f(p.WEIGHTS_0);if(t.width!==4||n.width!==4||t.values.length!==n.values.length||t.normalized||![5121,5123].incl
```

**File**: `site/public/demos/tidekeep/c/5p4tsgm6.js` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+import{xr,ve,Sr,g,x,re,T,j,gt,Er,y,m,M,u,X,on,be,we,r,c,cn,fn,dn,vt,Qr,bt,Rr,mn}from"/demos/tidekeep/c/client-ebcaxvxw.js";import{Be}from"/demos/tidekeep/c/7yq7y69v.js";import{Q,De,er,tr}from"/demos/tidekeep/c/j3f4c9c6.js";var Ie=g(!1),ae=g(void 0),Fe=g(void 0);var z=g(null),ie={unmount:0,pause:1,keep:2},Le=new Map,R=new Map;globalThis.peachMemoryWarning=()=>{for(let[e,t]of[...R])R.delete(e),t()};function Oe(e){let t=T(z),i=Er(),l=t?.request;return y(()=>{if(l&&e)return l(i,e)},[l,i,e]),{hidden:t?.hidden??!1}}function Ae(e,t){let i=T(z),[l,d]=u(Le),n=re((v,S)=>(d((C)=>C.get(v)===S?C:new Map(C).set(v,S)),()=>d((C)=>{if(!C.has(v))return C;let k=new Map(C);return k.delete(v),k})),[]),a;for(let v of l.values())(!a||ie[v]>ie[a])&&(a=v);Oe(e?void 0:a);let p=a??t,[s,o]=u(null),[f,b]=u(!1);e&&s===null&&o(p),!e&&s!==null&&o(null),!e&&f&&b(!1);let h=e?s??p:p;return y(()=>{if(!e||h!=="pause"||f)return;let v=Symbol();return R.set(v,()=>b(!0)),()=>{R.delete(v)}},[e,h,f]),{value:m(()=>({hidden:e||(i?.hidden??!1),request:n}),[e,i?.hidden,n]),mode:h,mounted:!e||h!=="unmount"&&!f}}function se({hidden:e,inactive:t="pause",children:i}){let{value:l,mode:d,mounted:n}=Ae(e,t);return r(z,{value:l,children:r(xr,{mode:e&&d==="pause"?"hidden":"visible",children:n&&r("div",{style:{display:e&&d==="keep"?"none":"contents"},children:i})})})}var Pe=g(void 0);function W(e){if(!(!e||e==="card"||e==="push"))return e==="sheet"||e==="formSheet"||e==="pageSheet"?"sheet":"modal"}function oe({screen:e,dismiss:t}){let i=T(Pe),l=W(e.options.presentation),d=l&&i?.[l],[n,a]=u(!1);return j(()=>a(!0),[]),d?r(d,{open:n,onOpenChange:(p)=>{p||t()},options:e.options,screen:e,children:e.element}):e.element}function O(e){if(e===null||typeof e!="object")return;if(!Array.isArray(e))return e;let t={};for(let i of e)Object.assign(t,O(i));return t}function G(e){return null}function le(e){return null}function de(e){return null}function ce(e){return null}function Ke(e){return null}function A(e){return null}var P=Object.assign(Ke,{Title:ce,Left:G,Right:le,BackButton:de,SearchBar:A});function ue(e,t){let{children:i,hidden:l,blurEffect:d}=t;if(l)return{...e,headerShown:!1};let n=O(t.style),a=O(t.largeStyle),p={...e,headerShown:!0};return d!==void 0&&(p.headerBlurEffect=d),n&&"backgroundColor"in n&&n.backgroundColor!==void 0&&(p.headerStyle={backgroundColor:n.backgroundColor},n.backgroundColor==="transparent"&&(p.headerTransparent=!0)),n&&"shadowColor"in n&&(p.headerShadowVisible=n.shadowColor!=="transparent"),a&&"backgroundColor"in a&&a.backgroundColor!==void 0&&(p.headerLargeStyle={backgroundColor:a.backgroundColor}),a&&"shadowColor"in a&&(p.headerLargeTitleShadowVisible=a.shadowColor!=="transparent"),ve.forEach(i,(s)=>{if(x(s)&&s.type===A){p.headerSearchBarOptions=s.props;return}if(x(s)&&(s.type===G||s.type===le)){s.props.asChild&&(p[s.type===G?"headerLeft":"headerRight"]=()=>s.props.children);return}if(x(s)&&s.type===de){let{children:b,style:h,src:v,withMenu:S,displayMode:C,hidden:k}=s.props;p.headerBackTitle=b,p.headerBackTitleStyle=h,p.headerBackIcon=v?{type:"image",source:v}:void 0,p.headerBackButtonMenuEnabled=S,p.headerBackButtonDisplayMode=C,p.headerBackVisible=k===void 0?void 0:!k;return}if(!x(s)||s.type!==ce)return;let o=O(s.props.style),f=O(s.props.largeStyle);if(s.props.children!==void 0&&(p.title=s.props.children),s.props.large!==void 0&&(p.headerLargeTitleEnabled=s.props.large),s.props.large&&(p.headerTransparent=!0),o){let{textAlign:b,...h}="textAlign"in o?o:{...o,textAlign:void 0};b!==void 0&&(p.headerTitleAlign=b),Object.keys(h).length&&(p.headerTitleStyle=h)}f&&(p.headerLargeTitleStyle=f)}),p}var Re=g(null);function pe(e){return null}function Z(e){return null}function N(e){return null}function fe(e){return null}function ye(e){return null}function he(e){return null}function me(e){return null}function ge(e){return null}function Ne(e){return null}function H({children:e,icon:t,image:i,iconRenderingMode:l}){let d,n,a,p=[];ve.forEach(e,(f)=>{typeof f=="string"||typeof f=="number"?p.push(f):x(f)&&f.type===ye?d??=f.props.children:x(f)&&f.type===he?n??=f.props:x(f)&&f.type===me&&(a??=f.props)});let s=i??(typeof t=="string"?void 0:t),o=n??(typeof t=="string"?{sf:t}:s&&{src:s,renderingMode:l});return{label:d??p.join(""),icon:o,badge:a}}function V(e){if(e)return"sf"in e?{type:"sfSymbol",name:e.sf}:("xcasset"in e)?{type:"xcasset",name:e.xcasset,renderingMode:e.renderingMode}:{type:"image",source:e.src,renderingMode:e.renderingMode}}function ke(e){return ve.toArray(e).flatMap((t)=>{if(x(t)&&t.type===N&&!t.props.hidden){let{label:d,icon:n}=H(t.props);return[{type:"submenu",label:t.props.title??d,icon:V(n),destructive:t.props.destructive,inline:t.props.inline,layout:t.props.palette?"palette":void 0,items:ke(t.props.children)}]}if(!x(t)||t.type!==fe)return[];let{label:i,icon:l}=H(t.props);return[{type:"action",label:i,icon:V(l),onClick:()=>t.props.onClick?.(),state:t.props.isOn?"on":void 0,disabled:t.props.disabled,destructive:t.props.destructive,hid
```

#### Recent Merged Pull Requests:
- **PR #1404** (2026-12-16): fix(site): rebuild the Tidekeep demo on One 3.10.0 (@natew)
- **PR #1400** (2026-12-14): docs(site): point agents at native components and fix the one/ui name (@natew)
- **PR #1388** (closed): feat(ui): inspect and cancel TextArea paste on web, macOS and Android (@aleclarson)
- **PR #1381** (2026-12-12): perf(site): speed up Tidekeep startup in WebKit (@natew)
- **PR #1377** (closed): Expose synchronous Android text measurement (@aleclarson)
- **PR #1373** (2026-12-12): fix(site): rebuild the Tidekeep demo so the repo checks out on Windows (@natew)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
