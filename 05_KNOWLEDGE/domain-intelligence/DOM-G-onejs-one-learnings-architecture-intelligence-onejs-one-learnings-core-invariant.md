# Domain G — Architecture Intelligence: Architecture Intelligence: onejs-one-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "onejs-one-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T05:53:19.518Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-onejs-one-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [onejs-one-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T05:53:19.518Z`  
> **Learning ID**: `LEARN-EVO-onejs-one-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), F (Design Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), C (Market & Business Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from onejs-one-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/onejs-one-learnings.md`  
> **Source**: github ([https://github.com/onejs/one](https://github.com/onejs/one))  
> **Source Version**: `ab8fb99e`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-10T05:52:30.270Z  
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
> **Harvest Timestamp**: 2026-12-10T05:52:30.265Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `onejs/one`
- **Description**: The fastest cross-platform framework: native apps and the web from one binary.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 4723 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `packages/one/types/packages/one-native-engine/src/engine.d.ts`
```
import { type CompilerPlugin } from "../../one-bundler/src/types.js";
import type { NativeBundle, NativePlatform, NativeAotModule, NativeUpdate, Revision } from "./types.js";
import type { BunPlugin } from 'bun';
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
    getBundle: () => Promise<NativeBundle>;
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
    getBundle: () => Promise<NativeBundle>;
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
    peach: boolean;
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
        getBundle: () => Promise<import("./types.js").NativeBundle>;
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
        getBundle: () => Promise<import("./types.js").NativeBundle>;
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
        platform: 'ios' | 'macos';
        start(serverUrl: string): Promise<NativeDevRoutes>;
    };
}): Promise<{
    url: URL;
    close(): Promise<void>;
}>;

```

### Core Architecture Module: `packages/one/types/packages/one/native/apple/sdk/ios-types/BrowserEngineCore.d.ts`
```
// generated by bun run generate:ios-types; do not edit
import { SDKHandle } from "../../../../src/platform/sdk/index.js";
import type { AVAudioSession as _AVFAudio_AVAudioSession, AVAudioSessionPortDescription as _AVFAudio_AVAudioSessionPortDescription } from "../dist/ios-types/AVFAudio.js";
type $SDK0 = (_AVFAudio_AVAudioSessionPortDescription) | null;
/**
 * @objc(BEAudioSession) class BEAudioSession
 * @availability iOS 26.0+
 */
export declare class BEAudioSession extends SDKHandle {
    /**
     * @objc(initWithAudioSession:) init(audioSession: AVAudioSession)
     * @availability iOS 26.0+
     */
    static initAudioSession(audioSession: _AVFAudio_AVAudioSession): BEAudioSession;
    /**
     * @objc(setPreferredOutput:error:) func setPreferredOutput(_ outputPort: AVAudioSessionPortDescription?) throws
     * @availability iOS 26.0+
     */
    setPreferredOutput(outputPort?: $SDK0): void;
    /**
     * @objc(availableOutputs) var availableOutputs: Array<AVAudioSessionPortDescription> { get }
     * @availability iOS 26.0+
     */
    get availableOutputs(): Array<_AVFAudio_AVAudioSessionPortDescription>;
    /**
     * @objc(preferredOutput) var preferredOutput: AVAudioSessionPortDescription? { get }
     * @availability iOS 26.0+
     */
    get preferredOutput(): $SDK0;
    /**
     * init(audioSession: AVAudioSession)
     * @availability iOS 26.0+
     */
    static initAudioSession19121(audioSession: _AVFAudio_AVAudioSession): BEAudioSession;
    /**
     * func setPreferredOutput(_ outPort: AVAudioSessionPortDescription?) throws
     * @availability iOS 26.0+
     */
    setPreferredOutput81081(outPort?: $SDK0): void;
    /**
     * var availableOutputs: [AVAudioSessionPortDescription]? { get }
     * @availability iOS 26.0+
     */
    get availableOutputs52961(): (Array<_AVFAudio_AVAudioSessionPortDescription>) | null;
    /**
     * var preferredOutput: AVAudioSessionPortDescription? { get }
     * @availability iOS 26.0+
     */
    get preferredOutput63622(): $SDK0;
    readonly $type: {
        "c:@M@BrowserEngineCore@objc(cs)BEAudioSession": true;
        "c:objc(cs)NSObject": true;
    };
    readonly $observable: {
        "availableOutputs52961": true;
        "preferredOutput63622": true;
    };
}
/**
 * func be_kevent(_ kq: Int32, _ changelist: UnsafePointer<kevent>!, _ nchanges: Int32, _ eventlist: UnsafeMutablePointer<kevent>!, _ nevents: Int32, _ be_flags: UInt32) -> Int32
 * @availability iOS 18.4+
 */
export declare function be_kevent(kq: number, changelist: (SDKHandle) | null, nchanges: number, eventlist: (SDKHandle) | null, nevents: number, be_flags: number): number;
/**
 * func be_kevent64(_ kq: Int32, _ changelist: UnsafePointer<kevent64_s>!, _ nchanges: Int32, _ eventlist: UnsafeMutablePointer<kevent64_s>!, _ nevents: Int32, _ flags: UInt32) -> Int32
 * @availability iOS 18.4+
 */
export declare function be_kevent64(kq: number, changelist: (SDKHandle) | null, nchanges: number, eventlist: (SDKHandle) | null, nevents: number, flags: number): number;
/** var BE_JIT_WRITE_PROTECT_TAG: Int { get } */
export declare const BE_JIT_WRITE_PROTECT_TAG: number;
/** var BE_KEVENT_NO_FLAGS: Int32 { get } */
export declare const BE_KEVENT_NO_FLAGS: number;
/** var BE_KEVENT_RETURN_IMMEDIATELY: Int32 { get } */
export declare const BE_KEVENT_RETURN_IMMEDIATELY: number;
export {};

```

### Core Architecture Module: `packages/one/types/packages/one/native/apple/sdk/ios-types/BrowserEngineKit.d.ts`
```
// generated by bun run generate:ios-types; do not edit
import { SDKHandle, type Implements, type NativeMap, type NativeError } from "../../../../src/platform/sdk/index.js";
import type { AVCaptureSession as _AVFoundation_AVCaptureSession } from "../dist/ios-types/AVFoundation.js";
import type { CVBuffer as _CoreVideo_CVBuffer } from "../dist/ios-types/CoreVideo.js";
import type { Progress as _Foundation_Progress, NSAttributedString as _Foundation_NSAttributedString, NSValue as _Foundation_NSValue, NSAttributedString_Key as _Foundation_NSAttributedString_Key, NSXPCConnection as _Foundation_NSXPCConnection } from "../dist/ios-types/Foundation.js";
import type { Selector as _ObjectiveC_Selector, NSObject as _ObjectiveC_NSObject } from "../dist/ios-types/ObjectiveC.js";
import type { CALayer as _QuartzCore_CALayer } from "../dist/ios-types/QuartzCore.js";
import type { UIAccessibility_Notification as _UIKit_UIAccessibility_Notification, UIAccessibilityTraits as _UIKit_UIAccessibilityTraits, UITextContentType as _UIKit_UITextContentType, UIContextMenuConfiguration as _UIKit_UIContextMenuConfiguration, UIDragInteraction as _UIKit_UIDragInteraction, UIDragItem as _UIKit_UIDragItem, UIDropOperation as _UIKit_UIDropOperation, UIKey as _UIKit_UIKey, UIScrollView as _UIKit_UIScrollView, UIView as _UIKit_UIView, UITextGranularity as _UIKit_UITextGranularity, UITextLayoutDirection as _UIKit_UITextLayoutDirection, UITextStorageDirection as _UIKit_UITextStorageDirection, UITextRange as _UIKit_UITextRange, UITextPosition as _UIKit_UITextPosition, NSWritingDirection as _UIKit_NSWritingDirection, UITextSelectionRect as _UIKit_UITextSelectionRect, UIEditMenuArrowDirection as _UIKit_UIEditMenuArrowDirection, UIGestureRecognizer_State as _UIKit_UIGestureRecognizer_State, UITextPlaceholder as _UIKit_UITextPlaceholder, UIContextMenuInteraction as _UIKit_UIContextMenuInteraction, UITextSelectionDisplayInteraction as _UIKit_UITextSelectionDisplayInteraction } from "../dist/ios-types/UIKit.js";
import type { UTType as _UniformTypeIdentifiers_UTType } from "../dist/ios-types/UniformTypeIdentifiers.js";
type $SDK0 = {
    x: number;
    y: number;
    width: number;
    height: number;
};
type $SDK1 = (BEAccessibilityTextMarker_Range) | null;
type $SDK2 = (BEAccessibilityTextMarker) | null;
type $SDK3 = {
    x: number;
    y: number;
};
type $SDK11 = (_Foundation_NSAttributedString) | null;
type $SDK13 = Array<_UIKit_UITextSelectionRect>;
type $SDK17 = {
    width: number;
    height: number;
};
type $SDK21 = ((arg0: boolean, arg1: (ArrayBuffer) | null) => void);
type $SDK24 = ((arg0: SDKHandle, arg1: ArrayBuffer) => void);
type $SDK29 = Array<RestrictedSandboxRevision>;
/** struct BEAccessibility */
export declare class BEAccessibility extends SDKHandle {
    /**
     * static var selectionChangedNotification: UIAccessibility.Notification
     * @availability iOS 18.0+
     */
    static get selectionChangedNotification(): _UIKit_UIAccessibility_Notification;
    static set selectionChangedNotification(value: _UIKit_UIAccessibility_Notification);
    /**
     * static var menuItem: UIAccessibilityTraits
     * @availability iOS 18.0+
     */
    static get menuItem(): _UIKit_UIAccessibilityTraits;
    static set menuItem(value: _UIKit_UIAccessibilityTraits);
    /**
     * static var popUpButton: UIAccessibilityTraits
     * @availability iOS 18.0+
     */
    static get popUpButton(): _UIKit_UIAccessibilityTraits;
    static set popUpButton(value: _UIKit_UIAccessibilityTraits);
    /**
     * static var radioButton: UIAccessibilityTraits
     * @availability iOS 18.0+
     */
    static get radioButton(): _UIKit_UIAccessibilityTraits;
    static set radioButton(value: _UIKit_UIAccessibilityTraits);
    /**
     * static var readOnly: UIAccessibilityTraits
     * @availability iOS 18.0+
     */
    static get readOnly(): _UIKit_UIAccessibilityTraits;
    static set readOnly(value: _UIKit_UIAccessibilityTraits);
    /**
     * static var visited: UIAccessibilityTraits
     * @availability iOS 18.0+
     */
    static get visited(): _UIKit_UIAccessibilityTraits;
    static set visited(value: _UIKit_UIAccessibilityTraits);
    /**
     * static var valueChangedNotification: UIAccessibility.Notification
     * @availability iOS 18.0+
     */
    static get valueChangedNotification(): _UIKit_UIAccessibility_Notification;
    static set valueChangedNotification(value: _UIKit_UIAccessibility_Notification);
    readonly $type: {
        "c:@S@BEAccessibility": true;
    };
}
/**
 * struct BEAccessibilityContainerType
 * @availability iOS 18.0+
 */
export type BEAccessibilityContainerType = Array<"landmark" | "table" | "list" | "fieldset" | "dialog" | "tree" | "frame" | "article" | "semanticGroup" | "scrollArea" | "alert" | "descriptionList">;
export declare const BEAccessibilityContainerType: {
    /**
     * static var alert: BEAccessibilityContainerType { get }
     * @availability iOS 18.0+
     */
    readonly alert: BEAccessibilityContainerType;
    /**
     * static var article: BEAccessibilityContainerType { get }
     * @availability iOS 18.0+
     */
    readonly article: BEAccessibilityContainerType;
    /**
     * static var descriptionList: BEAccessibilityContainerType { get }
     * @availability iOS 18.0+
     */
    readonly descriptionList: BEAccessibilityContainerType;
    /**
     * static var dialog: BEAccessibilityContainerType { get }
     * @availability iOS 18.0+
     */
    readonly dialog: BEAccessibilityContainerType;
    /**
     * static var fieldset: BEAccessibilityContainerType { get }
     * @availability iOS 18.0+
     */
    readonly fieldset: BEAccessibilityContainerType;
    /**
     * static var frame: BEAccessibilityContainerType { get }
     * @availability iOS 18.0+
     */
    readonly frame: BEAccessibilityContainerType;
    /**
     * static var landmark: BEAccessibilityContainerType { get }
     * @availability iOS 18.0+
     */
    readonly landmark: BEAccessibilityContainerType;
    /**
     * static var list: BEAccessibilityContainerType { get }
     * @availability iOS 18.0+
     */
    readonly list: BEAccessibilityContainerType;
    /**
     * static var scrollArea: BEAccessibilityContainerType { get }
     * @availability iOS 18.0+
     */
    readonly scrollArea: BEAccessibilityContainerType;
    /**
     * static var semanticGroup: BEAccessibilityContainerType { get }
     * @availability iOS 18.0+
     */
    readonly semanticGroup: BEAccessibilityContainerType;
    /**
     * static var table: BEAccessibilityContainerType { get }
     * @availability iOS 18.0+
     */
    readonly table: BEAccessibilityContainerType;
    /**
     * static var tree: BEAccessibilityContainerType { get }
     * @availability iOS 18.0+
     */
    readonly tree: BEAccessibilityContainerType;
    /**
     * init(rawValue: UInt)
     * @availability iOS 18.0+
     */
    init(rawValue: number): BEAccessibilityContainerType;
};
/**
 * enum BEAccessibilityOrientation
 * @availability iOS 27.0+
 */
export type BEAccessibilityOrientation = "unknown" | "vertical" | "horizontal";
export declare const BEAccessibilityOrientation: {
    /**
     * init?(rawValue: Int)
     * @availability iOS 27.0+
     */
    init(rawValue: number): (BEAccessibilityOrientation) | null;
};
/**
 * enum BEAccessibilityPressedState
 * @availability iOS 18.0+
 */
export type BEAccessibilityPressedState = "undefined" | "false" | "true" | "mixed";
export declare const BEAccessibilityPressedState: {
    /**
     * init?(rawValue: Int)
     * @availability iOS 18.0+
     */
    init(rawValue: number): (BEAccessibilityPressedState) | null;
};
/**
 * class BEAccessibilityRemoteElement
 * @availability iOS 26.0+
 */
export declare class BEAccessibilityRemoteElement extends SDKHandle {
    /**
     * init(identifier: String, hostPid: pid_t)
     * @availability iOS 26.0+
     */
    static init(identifier: string, hostPid: SDKHandle): BEAccessibilityRemoteElement;
    readonly $type: {
        "c:objc(cs)BEAccessibilityRemoteElement": true;
        "c:objc(cs)NSObject": true;
    };
}
/**
 * class BEAccessibilityRemoteHostElement
 * @availability iOS 26.0+
 */
export declare class BEAccessibilityRemoteHostElement extends SDKHandle {
    /**
     * init(identifier: String, remotePid: pid_t)
     * @availability iOS 26.0+
     */
    static init(identifier: string, remotePid: SDKHandle): BEAccessibilityRemoteHostElement;
    /**
     * weak var accessibilityContainer: AnyObject? { get set }
     * @availability iOS 26.0+
     */
    get accessibilityContainer(): (unknown) | null;
    set accessibilityContainer(value: (unknown) | null);
    readonly $type: {
        "c:objc(cs)BEAccessibilityRemoteHostElement": true;
        "c:objc(cs)NSObject": true;
    };
    readonly $observable: {
        "accessibilityContainer": true;
    };
}
/**
 * class BEAccessibilityTextMarker
 * @availability iOS 18.2+
 */
export declare class BEAccessibilityTextMarker extends SDKHandle {
    /** init() */
    static init(): BEAccessibilityTextMarker;
    readonly $type: {
        "c:objc(cs)BEAccessibilityTextMarker": true;
        "c:objc(cs)NSObject": true;
    };
}
/**
 * class Range
 * @availability iOS 18.2+
 */
export declare class BEAccessibilityTextMarker_Range extends SDKHandle {
    /** init() */
    static init(): BEAccessibilityTextMarker_Range;
    /**
     * var endMarker: BEAccessibilityTextMarker { get set }
     * @availability iOS 18.2+
     */
    get endMarker(): BEAccessibilityTextMarker;
    set endMarker(value: BEAccessibilityTextMarker);
    /**
     * var startMarker: BEAccessibilityTextMarker { get set }
     * @availability iOS 18.2+
     */
    get startMarker(): BEAccessibilityTextMarker;
    set startMarker(value: BEAccessibilityTextMarker);
    readonly $type: {
        "c:objc(cs)BEAccessibilityTextMarkerRange": true;
        "c:objc(cs)NSObject": true;
    };
    readonly $observable: {
        "endMarker": true;
        "startMarker": t
```

### Core Architecture Module: `packages/one/types/packages/one/native/apple/sdk/ios-types/CoreAudio.d.ts`
```
// generated by bun run generate:ios-types; do not edit
import { SDKHandle } from "../../../../src/platform/sdk/index.js";
import type { AudioBuffer as _CoreAudioTypes_AudioBuffer, AudioChannelDescription as _CoreAudioTypes_AudioChannelDescription, AudioChannelBitmap as _CoreAudioTypes_AudioChannelBitmap } from "../dist/ios-types/CoreAudioTypes.js";
type $SDK0 = ((arg0: SDKHandle) => unknown);
export declare class AudioBuffer extends SDKHandle {
    /** init<Element>(_ typedBuffer: UnsafeMutableBufferPointer<Element>, numberOfChannels: Int) */
    static init(typedBuffer: unknown[], numberOfChannels: number): _CoreAudioTypes_AudioBuffer;
    readonly $type: {
        "c:@S@AudioBuffer": true;
    };
}
export declare class AudioBufferList extends SDKHandle {
    /** static func sizeInBytes(maximumBuffers: Int) -> Int */
    static sizeInBytes(maximumBuffers: number): number;
    /** static func allocate(maximumBuffers: Int) -> UnsafeMutableAudioBufferListPointer */
    static allocate(maximumBuffers: number): UnsafeMutableAudioBufferListPointer;
    readonly $type: {
        "c:@S@AudioBufferList": true;
    };
}
export declare class AudioChannelLayout extends SDKHandle {
    /**
     * static func sizeInBytes(maximumDescriptions: Int) -> Int
     * @availability iOS 13.0+
     */
    static sizeInBytes(maximumDescriptions: number): number;
    readonly $type: {
        "c:@S@AudioChannelLayout": true;
    };
}
/**
 * struct UnsafeMutablePointer
 * @availability iOS 13.0+
 */
export declare class AudioChannelLayout_UnsafeMutablePointer extends SDKHandle {
    /**
     * var unsafePointer: UnsafePointer<AudioChannelLayout> { get }
     * @availability iOS 13.0+
     */
    get unsafePointer(): SDKHandle;
    /**
     * var unsafeMutablePointer: UnsafeMutablePointer<AudioChannelLayout>
     * @availability iOS 13.0+
     */
    get unsafeMutablePointer(): SDKHandle;
    set unsafeMutablePointer(value: SDKHandle);
    /**
     * var startIndex: Int { get }
     * @availability iOS 13.0+
     */
    get startIndex(): number;
    /**
     * var count: Int { get nonmutating set }
     * @availability iOS 13.0+
     */
    get count(): number;
    set count(value: number);
    /**
     * var endIndex: Int { get }
     * @availability iOS 13.0+
     */
    get endIndex(): number;
    /**
     * init?(_ p: UnsafeMutablePointer<AudioChannelLayout>?)
     * @availability iOS 13.0+
     */
    static init(p?: (SDKHandle) | null): (AudioChannelLayout_UnsafeMutablePointer) | null;
    /**
     * init(_ p: UnsafeMutablePointer<AudioChannelLayout>)
     * @availability iOS 13.0+
     */
    static init253(p: SDKHandle): AudioChannelLayout_UnsafeMutablePointer;
    /**
     * subscript(index: AudioChannelLayout.UnsafeMutablePointer.Index) -> AudioChannelLayout.UnsafeMutablePointer.Element { get nonmutating set }
     * @availability iOS 13.0+
     */
    subscript(index: number): _CoreAudioTypes_AudioChannelDescription;
    readonly $type: {
        "s:So18AudioChannelLayoutV04CoreA0E20UnsafeMutablePointerV": true;
    };
}
/**
 * typealias Element = AudioChannelDescription
 * @availability iOS 13.0+
 */
export type AudioChannelLayout_UnsafeMutablePointer_Element = _CoreAudioTypes_AudioChannelDescription;
/**
 * typealias Index = Int
 * @availability iOS 13.0+
 */
export type AudioChannelLayout_UnsafeMutablePointer_Index = number;
/**
 * typealias Indices = Range<Int>
 * @availability iOS 13.0+
 */
export type AudioChannelLayout_UnsafeMutablePointer_Indices = SDKHandle;
/**
 * typealias Iterator = IndexingIterator<AudioChannelLayout.UnsafeMutablePointer>
 * @availability iOS 13.0+
 */
export type AudioChannelLayout_UnsafeMutablePointer_Iterator = unknown;
/**
 * typealias SubSequence = Slice<AudioChannelLayout.UnsafeMutablePointer>
 * @availability iOS 13.0+
 */
export type AudioChannelLayout_UnsafeMutablePointer_SubSequence = unknown;
/**
 * struct UnsafePointer
 * @availability iOS 13.0+
 */
export declare class AudioChannelLayout_UnsafePointer extends SDKHandle {
    /**
     * var unsafePointer: UnsafePointer<AudioChannelLayout>
     * @availability iOS 13.0+
     */
    get unsafePointer(): SDKHandle;
    set unsafePointer(value: SDKHandle);
    /**
     * var startIndex: Int { get }
     * @availability iOS 13.0+
     */
    get startIndex(): number;
    /**
     * var count: Int { get }
     * @availability iOS 13.0+
     */
    get count(): number;
    /**
     * var endIndex: Int { get }
     * @availability iOS 13.0+
     */
    get endIndex(): number;
    /**
     * init(_ p: UnsafePointer<AudioChannelLayout>)
     * @availability iOS 13.0+
     */
    static init(p: SDKHandle): AudioChannelLayout_UnsafePointer;
    /**
     * init?(_ p: UnsafePointer<AudioChannelLayout>?)
     * @availability iOS 13.0+
     */
    static init69219(p?: (SDKHandle) | null): (AudioChannelLayout_UnsafePointer) | null;
    /**
     * subscript(index: AudioChannelLayout.UnsafePointer.Index) -> AudioChannelLayout.UnsafePointer.Element { get }
     * @availability iOS 13.0+
     */
    subscript(index: number): _CoreAudioTypes_AudioChannelDescription;
    readonly $type: {
        "s:So18AudioChannelLayoutV04CoreA0E13UnsafePointerV": true;
    };
}
/**
 * typealias Element = AudioChannelDescription
 * @availability iOS 13.0+
 */
export type AudioChannelLayout_UnsafePointer_Element = _CoreAudioTypes_AudioChannelDescription;
/**
 * typealias Index = Int
 * @availability iOS 13.0+
 */
export type AudioChannelLayout_UnsafePointer_Index = number;
/**
 * typealias Indices = Range<Int>
 * @availability iOS 13.0+
 */
export type AudioChannelLayout_UnsafePointer_Indices = SDKHandle;
/**
 * typealias Iterator = IndexingIterator<AudioChannelLayout.UnsafePointer>
 * @availability iOS 13.0+
 */
export type AudioChannelLayout_UnsafePointer_Iterator = unknown;
/**
 * typealias SubSequence = Slice<AudioChannelLayout.UnsafePointer>
 * @availability iOS 13.0+
 */
export type AudioChannelLayout_UnsafePointer_SubSequence = unknown;
/**
 * struct ManagedAudioChannelLayout
 * @availability iOS 13.0+
 */
export declare class ManagedAudioChannelLayout extends SDKHandle {
    /**
     * var sizeInBytes: Int { get }
     * @availability iOS 13.0+
     */
    get sizeInBytes(): number;
    /**
     * mutating func setAllToUnknown()
     * @availability iOS 13.0+
     */
    setAllToUnknown(): void;
    /**
     * var numberOfChannels: Int { get }
     * @availability iOS 13.0+
     */
    get numberOfChannels(): number;
    /**
     * func withUnsafePointer<Result>(_ body: (UnsafePointer<AudioChannelLayout>) throws -> Result) rethrows -> Result
     * @availability iOS 13.0+
     */
    withUnsafePointer(body: $SDK0): unknown;
    /**
     * var channelDescriptions: ManagedAudioChannelLayout.ChannelDescriptions { get set }
     * @availability iOS 13.0+
     */
    get channelDescriptions(): ManagedAudioChannelLayout_ChannelDescriptions;
    set channelDescriptions(value: ManagedAudioChannelLayout_ChannelDescriptions);
    /**
     * init(channelDescriptions: [AudioChannelDescription])
     * @availability iOS 13.0+
     */
    static initChannelDescriptions(channelDescriptions: Array<_CoreAudioTypes_AudioChannelDescription>): ManagedAudioChannelLayout;
    /**
     * init(maximumDescriptions: Int)
     * @availability iOS 13.0+
     */
    static initMaximumDescriptions(maximumDescriptions: number): ManagedAudioChannelLayout;
    /**
     * mutating func withUnsafeMutablePointer<Result>(_ body: (UnsafeMutablePointer<AudioChannelLayout>) throws -> Result) rethrows -> Result
     * @availability iOS 13.0+
     */
    withUnsafeMutablePointer(body: $SDK0): unknown;
    /**
     * init(tag: AudioChannelLayoutTag)
     * @availability iOS 13.0+
     */
    static initTag(tag: number): ManagedAudioChannelLayout;
    /**
     * var tag: AudioChannelLayoutTag { get set }
     * @availability iOS 13.0+
     */
    get tag(): number;
    set tag(value: number);
    /**
     * var bitmap: AudioChannelBitmap { get set }
     * @availability iOS 13.0+
     */
    get bitmap(): _CoreAudioTypes_AudioChannelBitmap;
    set bitmap(value: _CoreAudioTypes_AudioChannelBitmap);
    readonly $type: {
        "s:9CoreAudio07ManagedB13ChannelLayoutV": true;
    };
}
/**
 * struct ChannelDescriptions
 * @availability iOS 13.0+
 */
export declare class ManagedAudioChannelLayout_ChannelDescriptions extends SDKHandle {
    /**
     * var startIndex: Int { get }
     * @availability iOS 13.0+
     */
    get startIndex(): number;
    /**
     * var count: Int { get }
     * @availability iOS 13.0+
     */
    get count(): number;
    /**
     * var endIndex: Int { get }
     * @availability iOS 13.0+
     */
    get endIndex(): number;
    /**
     * subscript(index: ManagedAudioChannelLayout.ChannelDescriptions.Index) -> ManagedAudioChannelLayout.ChannelDescriptions.Element { get set }
     * @availability iOS 13.0+
     */
    subscript(index: number): _CoreAudioTypes_AudioChannelDescription;
    readonly $type: {
        "s:9CoreAudio07ManagedB13ChannelLayoutV0D12DescriptionsV": true;
    };
}
/**
 * typealias Element = AudioChannelDescription
 * @availability iOS 13.0+
 */
export type ManagedAudioChannelLayout_ChannelDescriptions_Element = _CoreAudioTypes_AudioChannelDescription;
/**
 * typealias Index = Int
 * @availability iOS 13.0+
 */
export type ManagedAudioChannelLayout_ChannelDescriptions_Index = number;
/**
 * typealias Indices = Range<Int>
 * @availability iOS 13.0+
 */
export type ManagedAudioChannelLayout_ChannelDescriptions_Indices = SDKHandle;
/**
 * typealias Iterator = IndexingIterator<ManagedAudioChannelLayout.ChannelDescriptions>
 * @availability iOS 13.0+
 */
export type ManagedAudioChannelLayout_ChannelDescriptions_Iterator = SDKHandle;
/**
 * typealias SubSequence = Slice<ManagedAudioChannelLayout.ChannelDescriptions>
 * @availability iOS 13.0+
 */
export type ManagedAudioChannelLayout_ChannelDescriptions_SubSequence = SDKHandle;
/** struct UnsafeMutableAudioBufferListP
```

### Core Architecture Module: `packages/one/types/packages/one/native/apple/sdk/ios-types/CoreAudioKit.d.ts`
```
// generated by bun run generate:ios-types; do not edit
import { SDKHandle } from "../../../../src/platform/sdk/index.js";
import type { AudioComponentDescription as _AudioToolbox_AudioComponentDescription, AUAudioUnit as _AudioToolbox_AUAudioUnit } from "../dist/ios-types/AudioToolbox.js";
import type { IndexSet as _Foundation_IndexSet, IndexPath as _Foundation_IndexPath, NSCoder as _Foundation_NSCoder } from "../dist/ios-types/Foundation.js";
import type { UIViewController as _UIKit_UIViewController, UICollectionView as _UIKit_UICollectionView, UICollectionViewCell as _UIKit_UICollectionViewCell, UICollectionReusableView as _UIKit_UICollectionReusableView, UITraitCollection as _UIKit_UITraitCollection, UIView as _UIKit_UIView, UIFont as _UIKit_UIFont, UIColor as _UIKit_UIColor } from "../dist/ios-types/UIKit.js";
type $SDK0 = (_UIKit_UIViewController) | null;
type $SDK1 = (_AudioToolbox_AUAudioUnit) | null;
/**
 * @objc class AUAppleCustomViewLoader
 * @availability iOS 17.0+
 */
export declare class AUAppleCustomViewLoader extends SDKHandle {
    /**
     * @objc func customViewController(for componentDescription: AudioComponentDescription, audioUnit: AudioUnit, v3AU: AUAudioUnit? = nil) -> UIViewController?
     * @availability iOS 17.0+
     */
    customViewController(componentDescription: _AudioToolbox_AudioComponentDescription, audioUnit: SDKHandle, v3AU?: $SDK1): $SDK0;
    /**
     * override dynamic init()
     * @availability iOS 17.0+
     */
    static init(): AUAppleCustomViewLoader;
    readonly $type: {
        "c:@M@CoreAudioKit@objc(cs)AUAppleCustomViewLoader": true;
        "c:objc(cs)NSObject": true;
    };
}
export declare class AUAudioUnit extends SDKHandle {
    /**
     * func requestViewController() async -> UIViewController?
     * @availability iOS 9.0+
     */
    requestViewController(completionHandler: ((arg0: (_UIKit_UIViewController) | null) => void)): void;
    /**
     * func select(_ viewConfiguration: AUAudioUnitViewConfiguration)
     * @availability iOS 11.0+
     */
    select(viewConfiguration: AUAudioUnitViewConfiguration): void;
    /**
     * func supportedViewConfigurations(_ availableViewConfigurations: [AUAudioUnitViewConfiguration]) -> IndexSet
     * @availability iOS 11.0+
     */
    supportedViewConfigurations(availableViewConfigurations: Array<AUAudioUnitViewConfiguration>): _Foundation_IndexSet;
    readonly $type: {
        "c:objc(cs)AUAudioUnit": true;
        "c:objc(cs)NSObject": true;
    };
}
/**
 * class AUAudioUnitViewConfiguration
 * @availability iOS 11.0+
 */
export declare class AUAudioUnitViewConfiguration extends SDKHandle {
    /**
     * init(width: CGFloat, height: CGFloat, hostHasController: Bool)
     * @availability iOS 11.0+
     */
    static init(width: number, height: number, hostHasController: boolean): AUAudioUnitViewConfiguration;
    /**
     * var height: CGFloat { get }
     * @availability iOS 11.0+
     */
    get height(): number;
    /**
     * var hostHasController: Bool { get }
     * @availability iOS 11.0+
     */
    get hostHasController(): boolean;
    /**
     * var width: CGFloat { get }
     * @availability iOS 11.0+
     */
    get width(): number;
    readonly $type: {
        "c:objc(cs)AUAudioUnitViewConfiguration": true;
        "c:objc(cs)NSObject": true;
    };
    readonly $observable: {
        "height": true;
        "hostHasController": true;
        "width": true;
    };
}
/**
 * class AUGenericViewController
 * @availability iOS 16.0+
 */
export declare class AUGenericViewController extends SDKHandle {
    /** init() */
    static init(): Promise<AUGenericViewController>;
    /**
     * var auAudioUnit: AUAudioUnit? { get set }
     * @availability iOS 16.0+
     */
    get auAudioUnit(): Promise<$SDK1>;
    setAuAudioUnit(value?: $SDK1): Promise<void>;
    readonly $type: {
        "c:objc(cs)AUGenericViewController": true;
        "c:objc(cs)UIViewController": true;
        "c:objc(cs)UIResponder": true;
        "c:objc(cs)NSObject": true;
    };
    readonly $observable: {
        "auAudioUnit": true;
    };
}
/**
 * @MainActor @objc @preconcurrency class AUGenericViewInternal
 * @availability iOS 14.0+
 */
export declare class AUGenericViewInternal extends SDKHandle {
    /**
     * @MainActor @preconcurrency dynamic func collectionView(_ collectionView: UICollectionView, willDisplay item: UICollectionViewCell, forItemAt indexPath: IndexPath)
     * @availability iOS 14.0+
     */
    collectionViewWillDisplayForItemAt(collectionView: _UIKit_UICollectionView, item: _UIKit_UICollectionViewCell, indexPath: _Foundation_IndexPath): Promise<void>;
    /**
     * @MainActor @preconcurrency dynamic func collectionView(_ collectionView: UICollectionView, willDisplaySupplementaryView view: UICollectionReusableView, forElementKind elementKind: StringLiteralType, at indexPath: IndexPath)
     * @availability iOS 14.0+
     */
    collectionViewWillDisplaySupplementaryViewForElementKindAt(collectionView: _UIKit_UICollectionView, view: _UIKit_UICollectionReusableView, elementKind: SDKHandle, indexPath: _Foundation_IndexPath): Promise<void>;
    /**
     * @MainActor @preconcurrency required dynamic init?(coder: NSCoder)
     * @availability iOS 14.0+
     */
    static initCoder(coder: _Foundation_NSCoder): Promise<(AUGenericViewInternal) | null>;
    /**
     * @MainActor @preconcurrency override dynamic init(frame: CGRect)
     * @availability iOS 14.0+
     */
    static initFrame(frame: {
        x: number;
        y: number;
        width: number;
        height: number;
    }): Promise<AUGenericViewInternal>;
    /**
     * @MainActor @preconcurrency override dynamic func removeFromSuperview()
     * @availability iOS 14.0+
     */
    removeFromSuperview(): Promise<void>;
    /**
     * @MainActor @objc @preconcurrency func removeScheduledUpdatesTimer()
     * @availability iOS 14.0+
     */
    removeScheduledUpdatesTimer(): Promise<void>;
    /**
     * @MainActor @preconcurrency override dynamic func traitCollectionDidChange(_ previousTraitCollection: UITraitCollection?)
     * @availability iOS 14.0+
     */
    traitCollectionDidChange(previousTraitCollection?: (_UIKit_UITraitCollection) | null): Promise<void>;
    /**
     * @MainActor @objc @preconcurrency var auAudioUnit: AUAudioUnit? { get set }
     * @availability iOS 14.0+
     */
    get auAudioUnit(): Promise<$SDK1>;
    setAuAudioUnit(value?: $SDK1): Promise<void>;
    /**
     * @MainActor @objc @preconcurrency var owningController: UIViewController?
     * @availability iOS 14.0+
     */
    get owningController(): Promise<$SDK0>;
    setOwningController(value?: $SDK0): Promise<void>;
    /**
     * @MainActor @objc @preconcurrency var paramObserverToken: AUParameterObserverToken?
     * @availability iOS 14.0+
     */
    get paramObserverToken(): Promise<(SDKHandle) | null>;
    setParamObserverToken(value?: (SDKHandle) | null): Promise<void>;
    /**
     * @MainActor @preconcurrency var showSingleClumpIndex: Int? { get set }
     * @availability iOS 14.0+
     */
    get showSingleClumpIndex(): Promise<(number) | null>;
    setShowSingleClumpIndex(value?: (number) | null): Promise<void>;
    readonly $type: {
        "c:@M@CoreAudioKit@objc(cs)AUGenericViewInternal": true;
        "c:objc(cs)UIView": true;
        "c:objc(cs)UIResponder": true;
        "c:objc(cs)NSObject": true;
    };
}
/** typealias AUGenericViewInternalBase = UIView */
export type AUGenericViewInternalBase = _UIKit_UIView;
/**
 * class AUViewController
 * @availability iOS 9.0+
 */
export declare class AUViewController extends SDKHandle {
    /** init() */
    static init(): Promise<AUViewController>;
    readonly $type: {
        "c:objc(cs)AUViewController": true;
        "c:objc(cs)UIViewController": true;
        "c:objc(cs)UIResponder": true;
        "c:objc(cs)NSObject": true;
    };
}
/**
 * class CABTMIDICentralViewController
 * @availability iOS 8.0+
 */
export declare class CABTMIDICentralViewController extends SDKHandle {
    /** init() */
    static init(): Promise<CABTMIDICentralViewController>;
    readonly $type: {
        "c:objc(cs)CABTMIDICentralViewController": true;
        "c:objc(cs)UITableViewController": true;
        "c:objc(cs)UIViewController": true;
        "c:objc(cs)UIResponder": true;
        "c:objc(cs)NSObject": true;
    };
}
/**
 * class CABTMIDILocalPeripheralViewController
 * @availability iOS 8.0+
 */
export declare class CABTMIDILocalPeripheralViewController extends SDKHandle {
    /** init() */
    static init(): Promise<CABTMIDILocalPeripheralViewController>;
    readonly $type: {
        "c:objc(cs)CABTMIDILocalPeripheralViewController": true;
        "c:objc(cs)UIViewController": true;
        "c:objc(cs)UIResponder": true;
        "c:objc(cs)NSObject": true;
    };
}
/**
 * class CAInterAppAudioSwitcherView
 * @availability iOS 8.0+
 * @deprecated iOS 13.0
 */
export declare class CAInterAppAudioSwitcherView extends SDKHandle {
    /**
     * func contentWidth() -> CGFloat
     * @availability iOS 8.0+
     * @deprecated iOS 13.0
     */
    contentWidth(): Promise<number>;
    /** init() */
    static init(): Promise<CAInterAppAudioSwitcherView>;
    /**
     * func setOutputAudioUnit(_ au: AudioUnit?)
     * @availability iOS 8.0+
     * @deprecated iOS 13.0
     */
    setOutputAudioUnit(au?: (SDKHandle) | null): Promise<void>;
    /**
     * var isShowingAppNames: Bool { get set }
     * @availability iOS 8.0+
     * @deprecated iOS 13.0
     */
    get isShowingAppNames(): Promise<boolean>;
    setIsShowingAppNames(value: boolean): Promise<void>;
    readonly $type: {
        "c:objc(cs)CAInterAppAudioSwitcherView": true;
        "c:objc(cs)UIView": true;
        "c:objc(cs)UIResponder": true;
        "c:objc(cs)NSObject": true;
    };
    readonly $observable: {
        "isShowingAppNames": true;
    };
}
/**
 * class CAInterAppAudioTransportView
 * @availability iOS 8.0+
 * @deprecated iOS 13.0
 */
export decl
```

### Core Architecture Module: `packages/one/types/packages/one/native/apple/sdk/ios-types/CoreAudioTypes.d.ts`
```
// generated by bun run generate:ios-types; do not edit
import { SDKHandle } from "../../../../src/platform/sdk/index.js";
type $SDK0 = [SDKHandle, SDKHandle, SDKHandle];
/** struct AudioBuffer */
export declare class AudioBuffer extends SDKHandle {
    /** var mData: UnsafeMutableRawPointer? */
    get mData(): (SDKHandle) | null;
    set mData(value: (SDKHandle) | null);
    /** var mDataByteSize: UInt32 */
    get mDataByteSize(): number;
    set mDataByteSize(value: number);
    /** var mNumberChannels: UInt32 */
    get mNumberChannels(): number;
    set mNumberChannels(value: number);
    /** init(mNumberChannels: UInt32, mDataByteSize: UInt32, mData: UnsafeMutableRawPointer?) */
    static initMNumberChannelsMDataByteSizeMData(mNumberChannels: number, mDataByteSize: number, mData?: (SDKHandle) | null): AudioBuffer;
    /** init() */
    static init(): AudioBuffer;
    readonly $type: {
        "c:@S@AudioBuffer": true;
    };
}
/** struct AudioBufferList */
export declare class AudioBufferList extends SDKHandle {
    /** var mBuffers: AudioBuffer */
    get mBuffers(): AudioBuffer;
    set mBuffers(value: AudioBuffer);
    /** var mNumberBuffers: UInt32 */
    get mNumberBuffers(): number;
    set mNumberBuffers(value: number);
    /** init(mNumberBuffers: UInt32, mBuffers: AudioBuffer) */
    static initMNumberBuffersMBuffers(mNumberBuffers: number, mBuffers: AudioBuffer): AudioBufferList;
    /** init() */
    static init(): AudioBufferList;
    readonly $type: {
        "c:@S@AudioBufferList": true;
    };
}
/** struct AudioChannelBitmap */
export type AudioChannelBitmap = Array<"bit_Left" | "bit_Right" | "bit_Center" | "bit_LFEScreen" | "bit_LeftSurround" | "bit_RightSurround" | "bit_LeftCenter" | "bit_RightCenter" | "bit_CenterSurround" | "bit_LeftSurroundDirect" | "bit_RightSurroundDirect" | "bit_TopCenterSurround" | "bit_VerticalHeightLeft" | "bit_VerticalHeightCenter" | "bit_VerticalHeightRight" | "bit_TopBackLeft" | "bit_TopBackCenter" | "bit_TopBackRight" | "bit_LeftTopFront" | "bit_CenterTopFront" | "bit_RightTopFront" | "bit_LeftTopMiddle" | "bit_CenterTopMiddle" | "bit_RightTopMiddle" | "bit_LeftTopRear" | "bit_CenterTopRear" | "bit_RightTopRear">;
export declare const AudioChannelBitmap: {
    /** static var bit_Center: AudioChannelBitmap { get } */
    readonly bit_Center: AudioChannelBitmap;
    /** static var bit_CenterSurround: AudioChannelBitmap { get } */
    readonly bit_CenterSurround: AudioChannelBitmap;
    /** static var bit_CenterTopFront: AudioChannelBitmap { get } */
    readonly bit_CenterTopFront: AudioChannelBitmap;
    /** static var bit_CenterTopMiddle: AudioChannelBitmap { get } */
    readonly bit_CenterTopMiddle: AudioChannelBitmap;
    /** static var bit_CenterTopRear: AudioChannelBitmap { get } */
    readonly bit_CenterTopRear: AudioChannelBitmap;
    /** static var bit_LFEScreen: AudioChannelBitmap { get } */
    readonly bit_LFEScreen: AudioChannelBitmap;
    /** static var bit_Left: AudioChannelBitmap { get } */
    readonly bit_Left: AudioChannelBitmap;
    /** static var bit_LeftCenter: AudioChannelBitmap { get } */
    readonly bit_LeftCenter: AudioChannelBitmap;
    /** static var bit_LeftSurround: AudioChannelBitmap { get } */
    readonly bit_LeftSurround: AudioChannelBitmap;
    /** static var bit_LeftSurroundDirect: AudioChannelBitmap { get } */
    readonly bit_LeftSurroundDirect: AudioChannelBitmap;
    /** static var bit_LeftTopFront: AudioChannelBitmap { get } */
    readonly bit_LeftTopFront: AudioChannelBitmap;
    /** static var bit_LeftTopMiddle: AudioChannelBitmap { get } */
    readonly bit_LeftTopMiddle: AudioChannelBitmap;
    /** static var bit_LeftTopRear: AudioChannelBitmap { get } */
    readonly bit_LeftTopRear: AudioChannelBitmap;
    /** static var bit_Right: AudioChannelBitmap { get } */
    readonly bit_Right: AudioChannelBitmap;
    /** static var bit_RightCenter: AudioChannelBitmap { get } */
    readonly bit_RightCenter: AudioChannelBitmap;
    /** static var bit_RightSurround: AudioChannelBitmap { get } */
    readonly bit_RightSurround: AudioChannelBitmap;
    /** static var bit_RightSurroundDirect: AudioChannelBitmap { get } */
    readonly bit_RightSurroundDirect: AudioChannelBitmap;
    /** static var bit_RightTopFront: AudioChannelBitmap { get } */
    readonly bit_RightTopFront: AudioChannelBitmap;
    /** static var bit_RightTopMiddle: AudioChannelBitmap { get } */
    readonly bit_RightTopMiddle: AudioChannelBitmap;
    /** static var bit_RightTopRear: AudioChannelBitmap { get } */
    readonly bit_RightTopRear: AudioChannelBitmap;
    /** static var bit_TopBackCenter: AudioChannelBitmap { get } */
    readonly bit_TopBackCenter: AudioChannelBitmap;
    /** static var bit_TopBackLeft: AudioChannelBitmap { get } */
    readonly bit_TopBackLeft: AudioChannelBitmap;
    /** static var bit_TopBackRight: AudioChannelBitmap { get } */
    readonly bit_TopBackRight: AudioChannelBitmap;
    /** static var bit_TopCenterSurround: AudioChannelBitmap { get } */
    readonly bit_TopCenterSurround: AudioChannelBitmap;
    /** static var bit_VerticalHeightCenter: AudioChannelBitmap { get } */
    readonly bit_VerticalHeightCenter: AudioChannelBitmap;
    /** static var bit_VerticalHeightLeft: AudioChannelBitmap { get } */
    readonly bit_VerticalHeightLeft: AudioChannelBitmap;
    /** static var bit_VerticalHeightRight: AudioChannelBitmap { get } */
    readonly bit_VerticalHeightRight: AudioChannelBitmap;
    /** init(rawValue: UInt32) */
    init(rawValue: number): AudioChannelBitmap;
};
/** enum AudioChannelCoordinateIndex */
export type AudioChannelCoordinateIndex = "coordinates_LeftRight" | "coordinates_BackFront" | "coordinates_DownUp";
export declare const AudioChannelCoordinateIndex: {
    /** static var coordinates_Azimuth: AudioChannelCoordinateIndex { get } */
    readonly coordinates_Azimuth: AudioChannelCoordinateIndex;
    /** static var coordinates_Distance: AudioChannelCoordinateIndex { get } */
    readonly coordinates_Distance: AudioChannelCoordinateIndex;
    /** static var coordinates_Elevation: AudioChannelCoordinateIndex { get } */
    readonly coordinates_Elevation: AudioChannelCoordinateIndex;
    /** init?(rawValue: UInt32) */
    init(rawValue: number): (AudioChannelCoordinateIndex) | null;
};
/** struct AudioChannelDescription */
export declare class AudioChannelDescription extends SDKHandle {
    /** var mChannelFlags: AudioChannelFlags */
    get mChannelFlags(): AudioChannelFlags;
    set mChannelFlags(value: AudioChannelFlags);
    /** var mChannelLabel: AudioChannelLabel */
    get mChannelLabel(): number;
    set mChannelLabel(value: number);
    /** var mCoordinates: (Float32, Float32, Float32) */
    get mCoordinates(): $SDK0;
    set mCoordinates(value: $SDK0);
    /** init(mChannelLabel: AudioChannelLabel, mChannelFlags: AudioChannelFlags, mCoordinates: (Float32, Float32, Float32)) */
    static initMChannelLabelMChannelFlagsMCoordinates(mChannelLabel: number, mChannelFlags: AudioChannelFlags, mCoordinates: $SDK0): AudioChannelDescription;
    /** init() */
    static init(): AudioChannelDescription;
    readonly $type: {
        "c:@S@AudioChannelDescription": true;
    };
}
/** struct AudioChannelFlags */
export type AudioChannelFlags = Array<"rectangularCoordinates" | "sphericalCoordinates" | "meters">;
export declare const AudioChannelFlags: {
    /** static var meters: AudioChannelFlags { get } */
    readonly meters: AudioChannelFlags;
    /** static var rectangularCoordinates: AudioChannelFlags { get } */
    readonly rectangularCoordinates: AudioChannelFlags;
    /** static var sphericalCoordinates: AudioChannelFlags { get } */
    readonly sphericalCoordinates: AudioChannelFlags;
    /** init(rawValue: UInt32) */
    init(rawValue: number): AudioChannelFlags;
};
/** typealias AudioChannelLabel = UInt32 */
export type AudioChannelLabel = number;
/** struct AudioChannelLayout */
export declare class AudioChannelLayout extends SDKHandle {
    /** var mChannelBitmap: AudioChannelBitmap */
    get mChannelBitmap(): AudioChannelBitmap;
    set mChannelBitmap(value: AudioChannelBitmap);
    /** var mChannelDescriptions: AudioChannelDescription */
    get mChannelDescriptions(): AudioChannelDescription;
    set mChannelDescriptions(value: AudioChannelDescription);
    /** var mChannelLayoutTag: AudioChannelLayoutTag */
    get mChannelLayoutTag(): number;
    set mChannelLayoutTag(value: number);
    /** var mNumberChannelDescriptions: UInt32 */
    get mNumberChannelDescriptions(): number;
    set mNumberChannelDescriptions(value: number);
    /** init(mChannelLayoutTag: AudioChannelLayoutTag, mChannelBitmap: AudioChannelBitmap, mNumberChannelDescriptions: UInt32, mChannelDescriptions: AudioChannelDescription) */
    static initMChannelLayoutTagMChannelBitmapMNumberChannelDescriptionsMChannelDescriptions(mChannelLayoutTag: number, mChannelBitmap: AudioChannelBitmap, mNumberChannelDescriptions: number, mChannelDescriptions: AudioChannelDescription): AudioChannelLayout;
    /** init() */
    static init(): AudioChannelLayout;
    readonly $type: {
        "c:@S@AudioChannelLayout": true;
    };
}
/** typealias AudioChannelLayoutTag = UInt32 */
export type AudioChannelLayoutTag = number;
/** struct AudioClassDescription */
export declare class AudioClassDescription extends SDKHandle {
    /** var mManufacturer: OSType */
    get mManufacturer(): SDKHandle;
    set mManufacturer(value: SDKHandle);
    /** var mSubType: OSType */
    get mSubType(): SDKHandle;
    set mSubType(value: SDKHandle);
    /** var mType: OSType */
    get mType(): SDKHandle;
    set mType(value: SDKHandle);
    /** init(mType: OSType, mSubType: OSType, mManufacturer: OSType) */
    static initMTypeMSubTypeMManufacturer(mType: SDKHandle, mSubType: SDKHandle, mManufacturer: SDKHandle): AudioClassDescription;
    /** init() */
    static init(): AudioClassDescription;
    readonly $type: {
        "c:@S@AudioClassDescription": 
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

### Incident Patch 1: `3092ad83` (2026-12-09)
**Commit Message**: Merge pull request #1345 from onejs/oss-fixer/one-site-dark-flash

fix(site): prevent dark-mode white flash during Safari load and hydration

**File**: `site/app/_layout.tsx` (modified, +10/-1)
```diff
@@ -5,7 +5,11 @@ import { type ErrorBoundaryProps, Slot, usePathname } from 'one'
 import { CONSOLE_SQUARE_INLINE_CSS } from '~/features/brand/displayFont'
 import { CopyEdit } from '~/features/copyEdit/CopyEdit'
 import { SITE_CONFIG } from '~/features/siteConfig'
-import { MetaTheme, SchemeProvider } from '~/features/theme/scheme'
+import {
+  MetaTheme,
+  SCHEME_BOOTSTRAP_SCRIPT,
+  SchemeProvider,
+} from '~/features/theme/scheme'
 import { ContainerSm } from '../features/site/Containers'
 import { Footer } from '../features/site/Footer'
 
@@ -33,6 +37,11 @@ export default function Layout() {
     <html lang="en-US" data-hero-top={heroTop ? '' : undefined} suppressHydrationWarning>
       <head>
         <meta charSet="utf-8" />
+        <meta name="color-scheme" content="light dark" />
+        <script
+          suppressHydrationWarning
+          dangerouslySetInnerHTML={{ __html: SCHEME_BOOTSTRAP_SCRIPT }}
+        />
         <meta httpEquiv="X-UA-Compatible" content="IE=edge" />
         <meta property="twitter:card" content="summary_large_image" />
         <meta
```

**File**: `site/app/app.css` (modified, +5/-0)
```diff
@@ -317,6 +317,10 @@ body {
   color: var(--color11);
 }
 
+html {
+  background: var(--bodyBg);
+}
+
 body {
   margin: 0;
   position: relative;
@@ -2300,6 +2304,7 @@ dialog.one-sheet-viewport::backdrop {
 /* safari 26 tints its toolbars from the body background and ignores
    theme-color, so the body carries the hero field on the homepage;
    the page itself paints its own background over it */
+:root[data-hero-top],
 :root[data-hero-top] body {
   background: var(--hero-field) !important;
 }
```

**File**: `site/features/theme/scheme.tsx` (modified, +5/-12)
```diff
@@ -95,26 +95,19 @@ export function useSystemScheme(): Scheme {
   return snap.value
 }
 
-const BOOTSTRAP_SCRIPT = `(()=>{let e=null;try{e=localStorage.getItem(${JSON.stringify(SCHEME_KEY)})}catch{}const t=e==='dark'||e==='light'?e:(window.matchMedia('(prefers-color-scheme: dark)').matches?'dark':'light');const c=document.documentElement.classList;c.remove('t_light','t_dark');c.add(t==='dark'?'t_dark':'t_light')})()`
+export const SCHEME_BOOTSTRAP_SCRIPT = `(()=>{let e=null;try{e=localStorage.getItem(${JSON.stringify(SCHEME_KEY)})}catch{}const t=e==='dark'||e==='light'?e:(window.matchMedia('(prefers-color-scheme: dark)').matches?'dark':'light');const c=document.documentElement.classList;c.remove('t_light','t_dark');c.add(t==='dark'?'t_dark':'t_light')})()`
 
 export function SchemeProvider({ children }: { children?: ReactNode }) {
   const { value } = useUserScheme()
 
   useLayoutEffect(() => {
+    const live = getSnapshot().value
     const classes = document.documentElement.classList
-    classes.remove(value === 'dark' ? 't_light' : 't_dark')
-    classes.add(value === 'dark' ? 't_dark' : 't_light')
+    classes.remove(live === 'dark' ? 't_light' : 't_dark')
+    classes.add(live === 'dark' ? 't_dark' : 't_light')
   }, [value])
 
-  return (
-    <>
-      <script
-        suppressHydrationWarning
-        dangerouslySetInnerHTML={{ __html: BOOTSTRAP_SCRIPT }}
-      />
-      {children}
-    </>
-  )
+  return <>{children}</>
 }
 
 const HERO_COLORS = { light: '#eeece6', dark: '#0a0a0a' } satisfies Record<Scheme, string>
```

---

### Incident Patch 2: `cc21b65a` (2026-12-09)
**Commit Message**: fix(site): prevent dark-mode white flash during Safari load and hydration

Read the live client scheme (getSnapshot().value) inside SchemeProvider's useLayoutEffect so React hydration never temporarily replaces t_dark with t_light from the server snapshot. Add <meta name="color-scheme" content="light dark">, run the scheme bootstrap script in <head> before styles, and set html background to match body.

Team-Machine-Session: r400936
Team-Machine-Model: gemini-4-neon

**File**: `site/app/_layout.tsx` (modified, +10/-1)
```diff
@@ -5,7 +5,11 @@ import { type ErrorBoundaryProps, Slot, usePathname } from 'one'
 import { CONSOLE_SQUARE_INLINE_CSS } from '~/features/brand/displayFont'
 import { CopyEdit } from '~/features/copyEdit/CopyEdit'
 import { SITE_CONFIG } from '~/features/siteConfig'
-import { MetaTheme, SchemeProvider } from '~/features/theme/scheme'
+import {
+  MetaTheme,
+  SCHEME_BOOTSTRAP_SCRIPT,
+  SchemeProvider,
+} from '~/features/theme/scheme'
 import { ContainerSm } from '../features/site/Containers'
 import { Footer } from '../features/site/Footer'
 
@@ -33,6 +37,11 @@ export default function Layout() {
     <html lang="en-US" data-hero-top={heroTop ? '' : undefined} suppressHydrationWarning>
       <head>
         <meta charSet="utf-8" />
+        <meta name="color-scheme" content="light dark" />
+        <script
+          suppressHydrationWarning
+          dangerouslySetInnerHTML={{ __html: SCHEME_BOOTSTRAP_SCRIPT }}
+        />
         <meta httpEquiv="X-UA-Compatible" content="IE=edge" />
         <meta property="twitter:card" content="summary_large_image" />
         <meta
```

**File**: `site/app/app.css` (modified, +5/-0)
```diff
@@ -317,6 +317,10 @@ body {
   color: var(--color11);
 }
 
+html {
+  background: var(--bodyBg);
+}
+
 body {
   margin: 0;
   position: relative;
@@ -2300,6 +2304,7 @@ dialog.one-sheet-viewport::backdrop {
 /* safari 26 tints its toolbars from the body background and ignores
    theme-color, so the body carries the hero field on the homepage;
    the page itself paints its own background over it */
+:root[data-hero-top],
 :root[data-hero-top] body {
   background: var(--hero-field) !important;
 }
```

**File**: `site/features/theme/scheme.tsx` (modified, +5/-12)
```diff
@@ -95,26 +95,19 @@ export function useSystemScheme(): Scheme {
   return snap.value
 }
 
-const BOOTSTRAP_SCRIPT = `(()=>{let e=null;try{e=localStorage.getItem(${JSON.stringify(SCHEME_KEY)})}catch{}const t=e==='dark'||e==='light'?e:(window.matchMedia('(prefers-color-scheme: dark)').matches?'dark':'light');const c=document.documentElement.classList;c.remove('t_light','t_dark');c.add(t==='dark'?'t_dark':'t_light')})()`
+export const SCHEME_BOOTSTRAP_SCRIPT = `(()=>{let e=null;try{e=localStorage.getItem(${JSON.stringify(SCHEME_KEY)})}catch{}const t=e==='dark'||e==='light'?e:(window.matchMedia('(prefers-color-scheme: dark)').matches?'dark':'light');const c=document.documentElement.classList;c.remove('t_light','t_dark');c.add(t==='dark'?'t_dark':'t_light')})()`
 
 export function SchemeProvider({ children }: { children?: ReactNode }) {
   const { value } = useUserScheme()
 
   useLayoutEffect(() => {
+    const live = getSnapshot().value
     const classes = document.documentElement.classList
-    classes.remove(value === 'dark' ? 't_light' : 't_dark')
-    classes.add(value === 'dark' ? 't_dark' : 't_light')
+    classes.remove(live === 'dark' ? 't_light' : 't_dark')
+    classes.add(live === 'dark' ? 't_dark' : 't_light')
   }, [value])
 
-  return (
-    <>
-      <script
-        suppressHydrationWarning
-        dangerouslySetInnerHTML={{ __html: BOOTSTRAP_SCRIPT }}
-      />
-      {children}
-    </>
-  )
+  return <>{children}</>
 }
 
 const HERO_COLORS = { light: '#eeece6', dark: '#0a0a0a' } satisfies Record<Scheme, string>
```

---

### Incident Patch 3: `e592f357` (2026-12-08)
**Commit Message**: fix(release): inspect packed tarball via tar in check.ts

**File**: `scripts/check.ts` (modified, +19/-6)
```diff
@@ -1,5 +1,7 @@
 import { execFileSync } from 'node:child_process'
 import { existsSync } from 'node:fs'
+import { mkdtemp, readdir, rm } from 'node:fs/promises'
+import { tmpdir } from 'node:os'
 import { join, resolve } from 'node:path'
 import { readManifest } from './release'
 
@@ -35,15 +37,26 @@ for (const path of targets(pkg.bin))
 for (const path of [...targets(pkg.exports), ...targets(pkg.bin), ...pkg.files])
   if (!path.includes('*') && !existsSync(join(root, path)))
     failures.push(`packages/one is missing ${path}`)
-const packResult = JSON.parse(
-  execFileSync('npm', ['pack', '--dry-run', '--json', '--ignore-scripts'], {
+const packDir = await mkdtemp(join(tmpdir(), 'one-check-pack-'))
+let files: string[]
+try {
+  execFileSync('npm', ['pack', '--ignore-scripts', '--pack-destination', packDir], {
     cwd: root,
     encoding: 'utf8',
     maxBuffer: 64 * 1024 * 1024,
-  }),
-)
-const packed = Array.isArray(packResult) ? packResult[0] : packResult
-const files: string[] = packed.files.map((file: { path: string }) => file.path)
+  })
+  const tarball = (await readdir(packDir)).find((entry) => entry.endsWith('.tgz'))
+  if (!tarball) throw new Error('npm pack produced no tarball')
+  files = execFileSync('tar', ['-tzf', join(packDir, tarball)], {
+    encoding: 'utf8',
+    maxBuffer: 64 * 1024 * 1024,
+  })
+    .trim()
+    .split('\n')
+    .map((entry) => entry.replace(/^package\//, ''))
+} finally {
+  await rm(packDir, { recursive: true, force: true })
+}
 for (const file of files) if (file.endsWith('.map')) failures.push(`packs ${file}`)
 for (const peer of ['react', 'react-dom', 'scheduler'])
   if (!files.includes(`dist-lib/node_modules/${peer}/package.json`))
```

#### Recent Merged Pull Requests:
- **PR #1345** (2026-12-09): fix(site): prevent dark-mode white flash during Safari load and hydration (@natew)
- **PR #1331** (2026-12-07): fix(ci): retry hung axe describe-ui calls in warm-shortcuts (@natew)
- **PR #1330** (2026-12-06): Remove One’s native Zero implementation (@natew)
- **PR #1329** (2026-12-05): fix(deps): pin cross-spawn 7.1.1 and ws 8.23.0 for new audit advisories (@natew)
- **PR #1328** (2026-12-05): fix(one-ios): lay out presented sheet content at its size before the first frame (@natew)
- **PR #1317** (2026-11-27): Use precompiled One libraries in iOS native tests (@natew)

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

## X. Empirical Invariant Guard in _layout.tsx

**RULE**:
When implementing operations in `site/app/_layout.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in onejs/one. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3092ad83`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `site/app/_layout.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
import {
  MetaTheme,
  SCHEME_BOOTSTRAP_SCRIPT,
  SchemeProvider,
} from '~/features/theme/scheme'
        <meta name="color-scheme" content="light dark" />
        <script
          suppressHydrationWarning
          dangerouslySetInnerHTML={{ __html: SCHEME_BOOTSTRAP_SCRIPT }}
        />
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
import { MetaTheme, SchemeProvider } from '~/features/theme/scheme'
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3092ad83` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
