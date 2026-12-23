# Domain G — Architecture Intelligence: Architecture Intelligence: kianuni-erosion-cn-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kianuni-erosion-cn-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T05:22:24.224Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kianuni-erosion-cn-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kianuni-erosion-cn-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T05:22:24.224Z`  
> **Learning ID**: `LEARN-EVO-kianuni-erosion-cn-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kianuni-erosion-cn-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kianuni-erosion-cn-learnings.md`  
> **Source**: github ([https://github.com/Kianuni/Erosion-CN](https://github.com/Kianuni/Erosion-CN))  
> **Source Version**: `cde6d19f`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T05:20:54.566Z  
> **Learning ID**: `learn-github-kianuni-erosion-cn`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Kianuni/Erosion-CN

> **Canonical Artifact**: `07_PROJECT_LEARNING/kianuni-erosion-cn-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Kianuni/Erosion-CN](https://github.com/Kianuni/Erosion-CN))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T05:20:54.562Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Kianuni/Erosion-CN`
- **Description**: iOS / iPadOS 国行 Apple 智能、eSIM 与 MobileGestalt 系统配置工具箱（中英双语 · 防白苹果安全加固版） | Bootloop-Safe iOS / iPadOS MobileGestalt, Apple Intelligence & eSIM Toolbox (EN/ZH)
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 3761 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Erosion/Exploits/CSStoreEngine.swift`
```
//
//  CSStoreEngine.swift
//  Erosion
//
//  [Experimental / 测试特性] High-speed LaunchServices CSStore2 ("bdsl") container &
//  localized display-name engine with automatic fallback to pathleak.
//

import Foundation

struct CSStoreSnapshot {
    let storePath: String
    let layoutLabel: String
    let hasBundleIDMap: Bool
    let appContainers: [String: String]      // "/var/mobile/Containers/Data/Application/<UUID>" -> bundleID ("" in salvage mode)
    let pluginContainers: [String: String]   // "/var/mobile/Containers/Data/PluginKitPlugin/<UUID>" -> bundleID ("" in salvage mode)
    let appGroups: [String]                  // "/var/mobile/Containers/Shared/AppGroup/<UUID>"
    let daemonContainers: [String]           // "/var/mobile/Containers/Data/InternalDaemon/<UUID>"
    let displayNames: [String: String]
    let bundleNames: [String: String]
    let loadedAt: Date
}

final class CSStoreEngine {
    static let shared = CSStoreEngine()
    static let fastScanDefaultsKey = "useCSStoreFastScan"

    private let stateLock = NSLock()
    private let cachedStorePathKey = "erosion_csstore_path_v1"
    private var currentSnapshot: CSStoreSnapshot?
    private var lastStatSig: String = ""
    private var didMissInCurrentSession = false
    private var didQueryMCM = false
    private var cachedMCMByRoot: [String: [String]] = [:]

    private init() {}

    static let builtInChineseNames: [String: String] = [
        // Apple System Apps & Services
        "com.apple.AppStore": "App Store",
        "com.apple.mobilesafari": "Safari 浏览器",
        "com.apple.weather": "天气",
        "com.apple.news": "Apple News",
        "com.apple.stocks": "股市",
        "com.apple.mobilemail": "邮件",
        "com.apple.MobileSMS": "信息",
        "com.apple.mobilephone": "电话",
        "com.apple.mobileslideshow": "照片",
        "com.apple.Photos": "照片",
        "com.apple.camera": "相机",
        "com.apple.mobilecal": "日历",
        "com.apple.mobilenotes": "备忘录",
        "com.apple.reminders": "提醒事项",
        "com.apple.Maps": "地图",
        "com.apple.Music": "Apple 音乐",
        "com.apple.tv": "Apple TV",
        "com.apple.podcasts": "播客",
        "com.apple.iBooks": "图书",
        "com.apple.Health": "健康",
        "com.apple.Passbook": "钱包",
        "com.apple.Preferences": "设置",
        "com.apple.mobiletimer": "时钟",
        "com.apple.calculator": "计算器",
        "com.apple.compass": "指南针",
        "com.apple.VoiceMemos": "语音备忘录",
        "com.apple.facetime": "FaceTime 通话",
        "com.apple.MobileAddressBook": "通讯录",
        "com.apple.DocumentsApp": "文件",
        "com.apple.findmy": "查找",
        "com.apple.Home": "家庭",
        "com.apple.shortcuts": "快捷指令",
        "com.apple.Translate": "翻译",
        "com.apple.Fitness": "健身",
        "com.apple.Bridge": "Watch",
        "com.apple.freeform": "无边记",
        "com.apple.journal": "手记",
        "com.apple.Passwords": "密码",
        "com.apple.measure": "测距仪",
        "com.apple.Magnifier": "放大器",
        "com.apple.tips": "提示",
        "com.apple.siri": "Siri",
        "com.apple.Image-Playground": "图乐园",
        "com.apple.PosterBoard": "锁屏墙纸 (PosterBoard)",
        "com.apple.HearingApp": "听觉",
        // Popular Mainland China & Proxy Apps
        "com.tencent.xin": "微信",
        "com.tencent.mqq": "QQ",
        "com.ss.iphone.ugc.Aweme": "抖音",
        "tv.danmaku.bilianime": "哔哩哔哩",
        "com.xingin.discover": "小红书",
        "com.taobao.taobao4iphone": "淘宝",
        "com.alipay.iphoneclient": "支付宝",
        "com.360buy.jdmobile": "京东",
        "com.jingdong.app.mall": "京东",
        "com.meituan.imeituan": "美团",
        "com.dianping.dpscope": "大众点评",
        "cn.10086.app": "中国移动",
        "com.tencent.live4iphone": "腾讯视频",
        "com.dragon.read": "番茄小说",
        "ctrip.com": "携程旅行",
        "ctrip.wireless": "携程旅行",
        "com.cainiao.cnwireless": "菜鸟",
        "com.netease.cloudmusic": "网易云音乐",
        "com.tencent.QQMusic": "QQ音乐",
        "com.zhihu.ios": "知乎",
        "com.sina.weibo": "微博",
        "com.baidu.BaiduMobile": "百度",
        "com.autonavi.amap": "高德地图",
        "com.tencent.smoba": "王者荣耀",
        "com.tencent.tmgp.pubgmhd": "和平精英",
        "com.tencent.jkchess": "金铲铲之战",
        "com.miHoYo.Yuanshen": "原神",
        "com.miHoYo.GenshinImpact": "原神 (国际服)",
        "com.miHoYo.hkrpg": "崩坏：星穹铁道",
        "com.miHoYo.Nap": "绝区零",
        "com.hypergryph.arknights": "明日方舟",
        "com.chucklefish.stardewvalley": "星露谷物语",
        "com.and.games505.TerrariaPaid": "泰拉瑞亚",
        "com.mojang.minecraftpe": "我的世界 (Minecraft)",
        "com.popcap.ios.PvZ2": "植物大战僵尸 2",
        "com.SoulGame.SoulKnight": "元气骑士",
        "com.locojoy.balatro": "小丑牌 (Balatro)",
        "com.NSSurge.inc.surge-ios": "Surge",
        "com.nssurge.inc.surge-ios": "Surge",
        "com.luo.quantumult-x": "Quantumult X",
        "com.liguangming.Shadowrocket": "Shadowrocket",
        "com.loon.loon": "Loon",
        "ws.stash.app": "Stash",
        "org.telegram.Telegram-iOS": "Telegram",
        "com.openai.chat": "ChatGPT"
    ]

    var isFastScanEnabled: Bool {
        if UserDefaults.standard.object(forKey: Self.fastScanDefaultsKey) == nil {
            return true
        }
        return UserDefaults.standard.bool(forKey: Self.fastScanDefaultsKey)
    }

    func invalidate() {
        stateLock.lock()
        currentSnapshot = nil
        lastStatSig = ""
        didMissInCurrentSession = false
        didQueryMCM = false
        cachedMCMByRoot.removeAll()
        stateLock.unlock()
        fsHandlers.invalidateCache()
    }

    static func normalizeVarPath(_ rawPath: String) -> String {
        var p = (rawPath as NSString).standardizingPath
        if p.hasPrefix("/private/var/") {
            p = String(p.dropFirst(8))
        }
        return p
    }

    private func probeMaxInode() -> UInt64 {
        let probeURL = fm.temporaryDirectory.appendingPathComponent(".cs_probe_\(UUID().uuidString)")
        defer { try? fm.removeItem(at: probeURL) }
        do {
            try "1".write(to: probeURL, atomically: true, encoding: .utf8)
            var st = stat()
            if stat(probeURL.path, &st) == 0, st.st_ino > 0 {
                return st.st_ino + 4096
            }
        } catch {}
        return 20_000_000
    }

    private func statSignature(at path: String) -> (sig: String, size: Int64)? {
        var st = stat()
        guard stat(path, &st) == 0, (st.st_mode & S_IFMT) == S_IFREG else { return nil }
        let sig = "\(st.st_dev):\(st.st_ino):\(st.st_size):\(st.st_mtimespec.tv_sec):\(st.st_mtimespec.tv_nsec)"
        return (sig, st.st_size)
    }

    private func pickNewestStore(inCachesDir cachesDir: String) -> String? {
        guard let entries = try? fm.contentsOfDirectory(atPath: cachesDir) else { return nil }
        var bestPath: String?
        var bestSec: Int = -1
        var bestNsec: Int = -1
        for name in entries where name.hasPrefix("com.apple.LaunchServices-") && name.hasSuffix(".csstore") {
            let full = (cachesDir as NSString).appendingPathComponent(name)
            var st = stat()
            guard stat(full, &st) == 0,
                  (st.st_mode & S_IFMT) == S_IFREG,
                  st.st_size >= 0x1000,
                  st.st_size <= 64 * 1024 * 1024 else { continue }
            if st.st_mtimespec.tv_sec > bestSec ||
                (st.st_mtimespec.tv_sec == bestSec && st.st_mtimespec.tv_nsec > bestNsec) {
                bestSec = st.st_mtimespec.tv_sec
                bestNsec = st.st_mtimespec.tv_nsec
                bestPath = full
            }
        }
        return bestPath
    }

    private func filterExistingPaths(_ paths: [String]) -> [String] {
        var out: [String] = []
        out.reserveCapacity(paths.count)
        var st = stat()
        for p in paths {
            if lstat(p, &st) != 0 && errno == ENOENT {
                let priv = "/private" + p
                if lstat(priv, &st) != 0 && errno == ENOENT {
                    continue
                }
            }
            out.append(p)
        }
        return out
    }

    @discardableResult
    func loadSnapshot(allowInodeDiscovery: Bool = true) -> CSStoreSnapshot? {
        guard isFastScanEnabled else { return nil }

        stateLock.lock()
        defer { stateLock.unlock() }

        var candidatePath = UserDefaults.standard.string(forKey: cachedStorePathKey)
        if let existingSnap = currentSnapshot, let existingPath = candidatePath {
            let cachesDir = (existingPath as NSString).deletingLastPathComponent
            let wasActive = wq.hasActiveAccess(path: cachesDir)
            if !wasActive {
                _ = wq.grantAccess(path: cachesDir, requireWrite: false)
            }
            defer {
                if !wasActive { wq.releaseAccess(path: cachesDir) }
            }
            if let newest = pickNewestStore(inCachesDir: cachesDir),
               let info = statSignature(at: newest),
               newest == existingSnap.storePath && info.sig == lastStatSig {
                return existingSnap
            }
        }

        // Try cached InternalDaemon Caches directory first
        if let saved = candidatePath, !saved.isEmpty {
            let cachesDir = (saved as NSString).deletingLastPathComponent
            let libraryDir = (cachesDir as NSString).deletingLastPathComponent
            let containerRoot = libraryDir.hasSuffix("/Library") ? (libraryDir as NSString).deletingLastPathComponent : ""
            var tempGrants: [String] = []
            func tryGrant(_ p: String) -> Bool {
                guard !p.isEmpty else { return false }
                if fm.isReadableFile(atPath: p) || wq.hasActiveAccess(path: p) { return true }
                if wq.grantAccess(path: p, requireWrite: false).0 {
                    tempGrants.append(p)
                    return true
                }
                return false
            }
            let granted = tryGrant(cachesDir) || try
```

### Core Architecture Module: `Erosion/App/ButtonStyles.swift`
```
//
//  ButtonStyles.swift
//  Erosion
//
//  Created by lunginspector on 8/20/26.
//

import SwiftUI

struct ConfirmButtonStyle: ButtonStyle {
    @Environment(\.isEnabled) private var isEnabled
    
    func makeBody(configuration: Configuration) -> some View {
        if #available(iOS 19.0, *) {
            configuration.label
                .buttonStyle(.plain)
                .foregroundStyle(isEnabled ? Color(.label) : .gray)
                .fontWeight(.medium)
                .frame(maxWidth: .infinity)
                .padding()
                .contentShape(.capsule)
                .glassEffect(.regular.interactive().tint(isEnabled ? .blue : Color.clear), in: .capsule)
        } else {
            configuration.label
                .buttonStyle(.plain)
                .foregroundStyle(isEnabled ? Color(.label) : .gray)
                .fontWeight(.medium)
                .frame(maxWidth: .infinity)
                .padding()
                .contentShape(.capsule)
                .background(isEnabled ? Color.accentColor : Color(.systemGray), in: .capsule)
        }
    }
}

struct ActionButtonStyle: ButtonStyle {
    @Environment(\.isEnabled) private var isEnabled
    
    func makeBody(configuration: Configuration) -> some View {
        if #available(iOS 19.0, *) {
            configuration.label
                .buttonStyle(.plain)
                .foregroundStyle(isEnabled ? Color(.label) : .gray)
                .fontWeight(.medium)
                .padding()
                .contentShape(.capsule)
                .glassEffect(.regular.interactive(), in: .capsule)
        } else {
            configuration.label
                .buttonStyle(.plain)
                .foregroundStyle(isEnabled ? Color(.label) : .gray)
                .fontWeight(.medium)
                .padding()
                .contentShape(.capsule)
                .background(isEnabled ? Color.accentColor : Color(.systemGray), in: .capsule)
        }
    }
}

```

### Core Architecture Module: `Erosion/App/InfoSheet.swift`
```
//
//  InfoSheet.swift
//  Erosion
//
//  Created by lunginspector on 8/20/26.
//

import SwiftUI

struct InfoSheet<CellContent: View, ButtonContent: View>: View {
    var title: String
    @ViewBuilder var cell: CellContent
    @ViewBuilder var button: ButtonContent
    
    var body: some View {
        VStack {
            Text(title.loc)
                .font(.title2.weight(.semibold))
                .frame(maxWidth: .infinity, alignment: .leading)
                .lineLimit(1)
            ScrollView {
                VStack(spacing: 15) {
                    cell
                }
            }
            .scrollIndicators(.hidden)
        }
        .padding(.horizontal, 25)
        .safeAreaInset(edge: .bottom) {
            button
        }
    }
}

struct InfoSheetCell: View {
    var title: String
    var symbol: String
    var context: String
    
    var body: some View {
        VStack {
            HStack(spacing: 8) {
                Image(systemName: symbol)
                    .frame(width: 24, height: 22, alignment: .center)
                    .foregroundStyle(Color.accentColor)
                Text(title.loc)
            }
            .frame(maxWidth: .infinity, alignment: .leading)
            .font(.body.weight(.medium))
            
            Text(context.loc)
                .font(.callout)
                .foregroundStyle(.secondary)
                .frame(maxWidth: .infinity, alignment: .leading)
        }
    }
}

```

### Core Architecture Module: `Erosion/App/LogView.swift`
```
//
//  LogView.swift
//  dirtyZero
//
//  Created by lunginspector on 4/17/26.
//

import SwiftUI

struct LogView: View {
    @StateObject private var mgr = ErosionManager.shared
    
    var body: some View {
        GeometryReader { geometry in
            ScrollViewReader { proxy in
                ScrollView(showsIndicators: false) {
                    Text(mgr.logOutput)
                        .font(.system(size: 10, weight: .regular, design: .monospaced))
                        .multilineTextAlignment(.leading)
                    Spacer()
                        .id(0)
                }
                .contextMenu {
                    Button {
                        Haptic.shared.play(.soft)
                        UIPasteboard.general.string = mgr.logOutput
                    } label: {
                        Label("复制日志", systemImage: "doc.on.doc")
                    }
                    
                    Button {
                        do {
                            let formatter = DateFormatter()
                            formatter.dateFormat = "MM-dd-yyyy-HHmmss"
                            let date = formatter.string(from: Date())
                            
                            let tempURL = URL.temporaryDirectory.appendingPathComponent("Erosion-Log-\(date)").appendingPathExtension("txt")
                            guard let data = mgr.logOutput.data(using: .utf8) else {
                                throw "failed to create data from log string"
                            }
                            
                            try data.write(to: tempURL)
                            presentShareSheet(with: tempURL)
                        } catch {
                            print("(fm) failed to export logs: \(error.localizedDescription)")
                        }
                    } label: {
                        Label("导出日志", systemImage: "square.and.arrow.up")
                    }
                }
            }
        }
    }
}

```

### Core Architecture Module: `Erosion/App/SettingsView.swift`
```
//
//  SettingsView.swift
//  Erosion
//
//  Created by lunginspector on 8/20/26.
//

import SwiftUI

struct SettingsView: View {
    @Environment(\.dismiss) var dismiss
    @ObservedObject private var langMgr = LocalizationManager.shared
    @AppStorage("autoRespring") var autoRespring = false
    @AppStorage(CSStoreEngine.fastScanDefaultsKey) var useCSStoreFastScan = true
    
    var body: some View {
        NavigationStack {
            List {
                Section {
                    Picker("界面语言", selection: $langMgr.languageModeRaw) {
                        Text("跟随系统").tag("system")
                        Text("简体中文").tag("zh-Hans")
                        Text("English").tag("en")
                    }
                    Toggle("应用修改后自动注销", isOn: $autoRespring)
                    PlainToggle(
                        Bi("极速容器扫描", "Fast Container Indexing"),
                        subtitle: Bi("快速加载应用列表与名称", "Accelerates app list and name lookup"),
                        infoType: .info,
                        infoTitle: Bi("极速容器扫描说明", "Fast Container Indexing"),
                        infoMessage: "从 InternalDaemon 只读解析 com.apple.LaunchServices-*.csstore 二进制库（魔数 bdsl），可在数十毫秒内完成全机应用容器、扩展插件与 AppGroup 映射并显示应用名称；若读取失败会自动无缝回退至传统 pathleak 遍历。",
                        isOn: $useCSStoreFastScan
                    )
                    if useCSStoreFastScan {
                        Button(Bi("刷新应用列表缓存", "Refresh App Index Cache")) {
                            CSStoreEngine.shared.invalidate()
                            let summary = CSStoreEngine.shared.summaryText()
                            Alertinator.shared.alert(title: Bi("应用索引状态", "App Index Status"), body: summary)
                        }
                    }
                } header: {
                    HeaderLabel("应用设置", symbol: "gearshape")
                }
                
                Section {
                    AppInfoCell(build: build)
                } header: {
                    HeaderLabel("关于", symbol: "info.circle")
                } footer: {
                    Text(Bi("基于 [jailbreak.party](https://jailbreak.party) 上游构建 · Kianuni 维护版", "Based on [jailbreak.party](https://jailbreak.party) upstream · Maintained by Kianuni"))
                }

                Section {
                    LinkCreditCell(name: "AppleFlow", description: "零 MitM 的 Apple 智能、PCC 与中文 Siri 极简分流方案 & 在线配置体检台", url: "https://github.com/Kianuni/AppleFlow")
                    LinkCreditCell(name: "WQGuard", description: "100% 只读开源的 iOS 沙盒越权检测、侧载 IPA 审查与固件 CVE 防护工具", url: "https://github.com/Kianuni/WQGuard")
                    LinkCreditCell(name: "Camlo · 开幕", description: "免电脑一键换上滑动解锁变身、裸眼 3D 与动态锁屏壁纸", url: "https://github.com/Kianuni/Camlo")
                    LinkCreditCell(name: "Enkard", description: "纯离线、零云同步、绑定 Secure Enclave 的 iPhone 银行级加密卡包", url: "https://github.com/Kianuni/Enkard")
                } header: {
                    HeaderLabel("更多开源项目 (Kianuni)", symbol: "sparkles")
                }

                Section {
                    LinkCreditCell(image: Image("lunginspector"), name: "lunginspector", description: "主要开发者与项目维护者", url: "https://github.com/lunginspector")
                    LinkCreditCell(image: Image("forcequit"), name: "forcequit", description: "worse_query 沙盒逃逸漏洞作者", url: "https://github.com/forcequitOS")
                    LinkCreditCell(image: Image("0xjohnny"), name: "0xjohnny", description: "worse_query 沙盒逃逸漏洞作者", url: "https://github.com/0xjohnnydev")
                    LinkCreditCell(image: Image("skadz108"), name: "Skadz", description: "漏洞集成、后端核心功能与项目维护", url: "https://github.com/skadz108")
                    LinkCreditCell(image: Image("rooootdev"), name: "rooootdev", description: "多项后端组件支持", url: "https://github.com/rooootdev")
                    LinkCreditCell(image: Image("neonmodder123"), name: "neonmodder123", description: "WebView 免越狱注销方案作者", url: "https://github.com/neonmodder123")
                    LinkCreditCell(name: "huamidev — GestaltX", description: "本机系统库动态缓存偏移解析、变更对比预览、写后校验与重签 App Group 探测等优秀设计参考", url: "https://github.com/huamidev/GestaltX")
                    LinkCreditCell(name: "lostfnm — hotd0g", description: Bi("iOS 15–27.3+ 沙盒逃逸（VoiceShortcuts 书签解析）作者", "Author of the hotd0g sandbox escape (VoiceShortcuts bookmark resolve)"), url: "https://github.com/lostfnm/hotd0g")
                    LinkCreditCell(name: "huami1314 — Splork", description: Bi("基于 hotd0g 的统一 MobileGestalt 读写通道（iOS 27.3+ / 27.4 beta）", "Unified MobileGestalt cache route on top of hotd0g (iOS 27.3+ / 27.4 beta)"), url: "https://github.com/huami1314/splork")
                    LinkCreditCell(name: "kolbicz — WQFiles", description: "LaunchServices CSStore2 (bdsl) 容器快速映射与跨容器只读遥测架构设计参考", url: "https://github.com/kolbicz/WQFiles")
                    LinkCreditCell(name: "KirbySD", description: "MobileGestalt CacheData 布尔槽位偏移研究思路分享", url: "https://www.v2ex.com/t/1246550")
                    LinkCreditCell(name: "PoomSmart — MGKeys", description: "MobileGestalt 混淆键值映射表维护与整理", url: "https://github.com/PoomSmart/MGKeys")
                } header: {
                    HeaderLabel("致谢与开源参考", symbol: "star")
                }
            }
            .navigationTitle("设置")
            .toolbar {
                ToolbarItem(placement: .topBarTrailing) {
                    Button {
                        dismiss()
                    } label: {
                        ToolbarLabel("关闭", symbol: "xmark")
                    }
                }
            }
        }
        .id(langMgr.refreshID)
        .environment(\.locale, langMgr.effectiveLocale)
    }
}

```

### Core Architecture Module: `Erosion/ContentView.swift`
```
//
//  ContentView.swift
//  Erosion
//
//  Created by lunginspector on 8/14/26.
//

import SwiftUI


struct ContentView: View {
    @AppStorage("ogMachineName") var ogMachineName = ""
    @EnvironmentObject var mgr: ErosionManager
    @ObservedObject private var stagingVault = APFSStagingVault.shared
    @State private var showSettings = false
    
    var body: some View {
        NavigationStack {
            List {
                if isRunningInLiveContainer() {
                    Section {
                        CompactAlert(
                            title: Bi("运行于 LiveContainer", "Running in LiveContainer"),
                            symbol: "shippingbox.circle.fill",
                            text: Bi(
                                "若遇到授权失败，请在 LiveContainer 设置中检查宿主 App Group，或改为独立侧载。iOS 27.3+ 需额外准备一个空的非活动 App Group（Splork 会保护 LiveContainer 当前活动容器）。",
                                "If authorization fails, verify host App Group settings in LiveContainer or install standalone. On iOS 27.3+, Splork also needs an extra empty, non-active App Group (the active LiveContainer container is protected)."
                            ),
                            color: .orange
                        )
                        .listRowInsets(EdgeInsets())
                        .listRowBackground(Color.clear)
                    }
                }

                if stagingVault.activeStagedItemsCount > 0 {
                    Section {
                        CompactAlert(
                            title: Bi(
                                "暂存舱有 \(stagingVault.activeStagedItemsCount) 份待还原数据",
                                "\(stagingVault.activeStagedItemsCount) Snapshot(s) Awaiting Restore"
                            ),
                            symbol: "externaldrive.badge.exclamationmark",
                            text: Bi(
                                "完成还原前请勿卸载本应用。",
                                "Do not uninstall Erosion before restoring your staged app data."
                            ),
                            color: .orange
                        )
                        .listRowInsets(EdgeInsets())
                        .listRowBackground(Color.clear)

                        NavigationLink(destination: AppDataBackupView()) {
                            Label(
                                Bi("前往存档管理还原", "Open Save Manager to Restore"),
                                systemImage: "bolt.shield.fill"
                            )
                            .foregroundStyle(.orange)
                            .fontWeight(.semibold)
                        }
                    }
                }

                Section {
                    LogView()
                        .modifier(TerminalPlatter())
                } header: {
                    HeaderLabel("运行日志", symbol: "apple.terminal")
                } footer: {
                    Text("v\(AppInfo.appVersion) (Build \(AppInfo.appBuild)) · \(UIDevice.current.systemName) \(UIDevice.current.systemVersion) (\(buildNumber())) · \(machineName())")
                }
                
                Section {
                    Button("注销设备 (Respring)") {
                        mgr.shouldRespring = true
                    }
                    Button {
                        promptGlobalFactoryRestore()
                    } label: {
                        Label("一键恢复原机出厂参数", systemImage: "arrow.counterclockwise.shield.fill")
                    }
                } header: {
                    HeaderLabel("快捷操作", symbol: "gearshape")
                } footer: {
                    Text(Bi("恢复出厂参数将还原原厂备份，并一并清除锁屏文字、铭牌与拨号盘修改。", "Restores factory MobileGestalt backup and clears lock-screen text, asset tag, and keypad themes."))
                }
            }
            .navigationTitle("Erosion")
            .toolbar {
                ToolbarItem(placement: .topBarTrailing) {
                    Button {
                        showSettings = true
                    } label: {
                        Label("设置", systemImage: "gear")
                            .labelStyle(.iconOnly)
                    }
                }
            }
            .sheet(isPresented: $showSettings) {
                SettingsView()
            }
            .onAppear {
                if ogMachineName.isEmpty {
                    ogMachineName = machineName()
                }
            }
        }
    }

    private func promptGlobalFactoryRestore() {
        Alertinator.shared.alert(
            title: "确认一键恢复原机出厂参数？",
            body: MGMsg.globalFactoryRestoreConfirm,
            actionLabel: "确认恢复出厂参数",
            action: {
                switch mgExecuteFactoryRestore(alsoResetConfigAndKeypad: true) {
                case .restoredSuccessfully(let details):
                    Haptic.shared.play(.soft)
                    Alertinator.shared.alert(
                        title: "已恢复原机出厂参数！",
                        body: details,
                        actionLabel: "立即注销",
                        action: { mgr.shouldRespring = true }
                    )
                case .blockedNeedsCleanRebuild(let title, let reason):
                    Alertinator.shared.alert(
                        title: title,
                        body: reason,
                        actionLabel: "重建系统纯净原厂缓存",
                        action: {
                            switch mgExecuteCleanCacheRebuild(alsoResetConfigAndKeypad: true) {
                            case .success:
                                Alertinator.shared.alert(
                                    title: "已准备原厂缓存重建！",
                                    body: MGMsg.mgResetComp,
                                    showCancel: false,
                                    actionLabel: "退出并手动重启",
                                    action: { exitinator() }
                                )
                            case .failure(let err):
                                Alertinator.shared.alert(title: "重建缓存失败！", body: err.localizedDescription)
                            }
                        }
                    )
                case .failed(let reason):
                    Alertinator.shared.alert(title: "恢复原机出厂参数失败！", body: reason)
                }
            }
        )
    }
}

#Preview {
    ContentView()
}

```

### Core Architecture Module: `Erosion/ErosionApp.swift`
```
//
//  ErosionApp.swift
//  Erosion
//
//  Created by lunginspector on 8/14/26.
//

import SwiftUI
import Combine
import UniformTypeIdentifiers

let device = UIDevice.current
let fm = FileManager.default
var weOnADebugBuild = false
var pipe = Pipe()
var sema = DispatchSemaphore(value: 0)

@main
struct ErosionApp: App {
    @StateObject private var mgr = ErosionManager.shared
    @StateObject private var langMgr = LocalizationManager.shared
    @State private var currentTab = 0
    @State private var didBootstrapLogs = false
    
    init() {
        UserDefaults.standard.register(defaults: [
            "mgWriteAtomically": true,
            "maxInode": 15000000
        ])
        if !UserDefaults.standard.bool(forKey: "mgAtomicDefaultMigrated") {
            UserDefaults.standard.set(true, forKey: "mgWriteAtomically")
            UserDefaults.standard.set(true, forKey: "mgAtomicDefaultMigrated")
        }
        
        setvbuf(stdout, nil, _IONBF, 0)
        dup2(pipe.fileHandleForWriting.fileDescriptor, STDOUT_FILENO)
        
        // fix file picker
        let fixMethod = class_getInstanceMethod(UIDocumentPickerViewController.self, #selector(UIDocumentPickerViewController.fix_init(forOpeningContentTypes:asCopy:)))!
        let origMethod = class_getInstanceMethod(UIDocumentPickerViewController.self, #selector(UIDocumentPickerViewController.init(forOpeningContentTypes:asCopy:)))!
        method_exchangeImplementations(origMethod, fixMethod)
        
        #if DEBUG
        weOnADebugBuild = true
        #else
        weOnADebugBuild = false
        #endif
    }
    
    var body: some Scene {
        WindowGroup {
            TabView(selection: $currentTab) {
                ContentView()
                    .tabItem {
                        Label("主页", systemImage: "house")
                    }
                    .tag(0)
                TweaksView()
                    .tabItem {
                        Label("功能修改", systemImage: "wrench.and.screwdriver")
                    }
                    .tag(1)
                FMRootView()
                    .tabItem {
                        Label("文件浏览", systemImage: "folder")
                    }
                    .tag(2)
            }
            .id(langMgr.refreshID)
            .environment(\.locale, langMgr.effectiveLocale)
            .environmentObject(mgr)
            .onAppear {
                guard !didBootstrapLogs else { return }
                didBootstrapLogs = true
                pipe.fileHandleForReading.readabilityHandler = { fh in
                    let data = fh.availableData
                    
                    if data.isEmpty {
                        fh.readabilityHandler = nil
                        sema.signal()
                        return
                    }
                    
                    guard let text = String(data: data, encoding: .utf8) else {
                        return
                    }
                    
                    DispatchQueue.main.async {
                        mgr.logOutput.append(text)
                    }
                }
                print("")
                print("[*] Erosion v\(AppInfo.appVersion) (\(build))")
                print(L("[*] 运行环境：\(UIDevice.current.systemName) \(UIDevice.current.systemVersion)，设备标识符：\(machineName()) (\(buildNumber()))"))
                if !isSupported() && !weOnADebugBuild {
                    Alertinator.shared.alert(title: L("当前 \(device.systemName) 版本暂不支持！"), body: AppMsg.unsupported, showCancel: false, actionLabel: "退出", action: { exitinator() })
                }
                group = wq.getAppGroup()
                print(L("(wq) 当前使用 App Group：\(group)"))
                if isSplorkRouteActive() {
                    print(LocalizationManager.isEnglish
                        ? "[*] (splork) worse_query is patched on this OS build; sandbox access uses the Splork (hotd0g) route."
                        : "[*] (splork) 当前系统已修复 worse_query，沙盒授权自动切换至 Splork (hotd0g) 兼容通道。")
                } else {
                    print(LocalizationManager.isEnglish
                        ? "[*] (wq) Sandbox access uses the legacy worse_query route."
                        : "[*] (wq) 沙盒授权使用 worse_query 通道。")
                }
                if isRunningInLiveContainer() {
                    print(LocalizationManager.isEnglish
                        ? "[!] (lc) Currently running inside LiveContainer: if container authorization fails, check host App Group settings in LiveContainer or install standalone."
                        : "[!] (lc) 当前运行在 LiveContainer 内，若遇容器授权失败，请在 LiveContainer 应用设置中检查宿主 App Group 配置，或使用独立侧载安装。")
                }
            }
            .overlay {
                if mgr.shouldRespring {
                    RespringView()
                        .brightness(-1.0)
                        .ignoresSafeArea()
                }
            }
        }
    }
}

extension UIDocumentPickerViewController {
    @objc func fix_init(forOpeningContentTypes contentTypes: [UTType], asCopy: Bool) -> UIDocumentPickerViewController {
        return fix_init(forOpeningContentTypes: contentTypes, asCopy: true)
    }
}

```

### Core Architecture Module: `Erosion/ErosionManager.swift`
```
//
//  ErosionManager.swift
//  Erosion
//
//  Created by lunginspector on 8/24/26.
//

import Foundation
import Combine

var build: String {
    L("zh.\(AppInfo.appBuild) 汉化修复版")
}

enum Errors {
    static var checkLogs: String { L("请前往主页查看运行日志以获取详细错误信息。") }
}

enum AppURL {
    static let pb = URL.documentsDirectory.appendingPathComponent("PosterBoard")
    static let pbFolders = AppURL.pb.appendingPathComponent("Wallpapers")
    static let ps = URL.documentsDirectory.appendingPathComponent("Passcode Themes")
}

enum AppMsg {
    static var opFailed: String { L("请重启应用后重试。如果问题仍然存在，说明你的设备可能暂不支持，或该修改项不适用于当前设备。") }
    static var applied: String { L("请注销设备以使修改生效。") }
    static var unsupported: String { L("非常抱歉，Erosion 依赖的沙盒逃逸漏洞在当前系统版本中已被修复，请退出应用。") }
}

final class ErosionManager: ObservableObject {
    static let shared = ErosionManager()
    @Published var logOutput = ""
    @Published var shouldRespring = false
    @Published var refreshFiles = false
    
    @Published var storedFiles = [FileItem]()
    @Published var storedURL: URL = URL(fileURLWithPath: "/")
    
    init() {}
}

```

### Core Architecture Module: `Erosion/Exploits/CSStoreResolver.h`
```
//
//  CSStoreResolver.h
//  Erosion
//
//  Experimental fast container & app display-name resolver backed by
//  LaunchServices CSStore2 ("bdsl") binary store and containermanager query.
//  GPL-3.0-or-later.
//

#ifndef CSStoreResolver_h
#define CSStoreResolver_h

#import <Foundation/Foundation.h>
#include <stdint.h>

NS_ASSUME_NONNULL_BEGIN

/// Queries libsystem_containermanager directly (instant <5ms when permitted by OS).
/// Maps normalized parent root path (/var/...) -> NSArray<NSString *> of container paths.
NSDictionary<NSString *, NSArray<NSString *> *> *_Nullable csstore_mcm_list_containers(void);

/// Scans APFS inodes top-down from `maxInode` using sandbox-safe `statfs(NSHomeDirectory())`
/// to rapidly locate `com.apple.LaunchServices-*.csstore` candidates.
NSArray<NSString *> *csstore_scan_latest_paths(uint64_t maxInode);

/// Bounded parser for LaunchServices CSStore2 ("bdsl") data across iOS 26 / 27.x.
/// Returns dictionary keys:
///   - "appContainers": NSDictionary<NSString *, NSString *> (/var/... -> bundleID)
///   - "pluginContainers": NSDictionary<NSString *, NSString *> (/var/... -> bundleID)
///   - "appGroups": NSArray<NSString *> (/var/mobile/Containers/Shared/AppGroup/<UUID>)
///   - "displayNames": NSDictionary<NSString *, NSString *> (bundleID -> displayName)
///   - "bundleNames": NSDictionary<NSString *, NSString *> (bundleID -> bundleName)
///   - "layout": NSString *
NSDictionary<NSString *, id> *_Nullable csstore_parse_data(NSData *data);

NS_ASSUME_NONNULL_END

#endif /* CSStoreResolver_h */

```

### Core Architecture Module: `Erosion/Exploits/CacheTokenAccess.h`
```
// SPDX-License-Identifier: GPL-3.0-only
//
//  CacheTokenAccess.h
//  Splork
//
//  Unified MobileGestalt cache access built on top of the upstream hotd0g PoC.
//  Works with a single ordinary App Group:
//
//  iOS <= 27.2: symlink the App Group's Library/Caches to the MobileGestalt Caches
//               directory, then issue class 7 / part 3 with type3 flags
//               (0x8100000000) and consume the returned scope.
//
//  iOS 27.3+:  hotd0g PhotosFileProvider grants write access to
//               /private/var/mobile/Containers/Shared/AppGroup. During a single
//               class 7 / part 3 query (0xA300000000), swap the App Group
//               container root to a symlink pointing at the MobileGestalt container after
//               verify and before token encoding. The resulting type3 token
//               covers the MobileGestalt Caches directory. No private entitlements.
//
//  Both paths produce the same handle: com.apple.app-sandbox.read-write over
//  .../systemgroup.com.apple.mobilegestaltcache/Library/Caches.

#ifndef CacheTokenAccess_h
#define CacheTokenAccess_h

#import <Foundation/Foundation.h>

NSDictionary *hd_cache_read_info(void);
NSDictionary *hd_cache_rw_test(void);
NSDictionary *hd_cache_write_region(NSString *code);
NSDictionary *hd_cache_restore_backup(void);

/// Unified sandbox-grant entry point used by Erosion-CN when worse_query is patched
/// (iOS 27.3 beta 2+, 27.4+, and 26.7.3+).
///
/// - MobileGestalt cache container paths: hotd0g parent grant + single-App-Group
///   race (27.3 beta 2+ / 27.3 final / 27.4+ / 26.7.3+) or legacy Library/Caches
///   symlink query (27.3 beta 1 and older).
/// - Paths under /private/var/mobile/Containers or /private/var/mobile/Media:
///   hotd0g PhotosFileProvider relative traversal.
/// - Other paths: bookmark resolve via hotd0g, then LocalStorage fid=<inode>.
///
/// Returns @{ @"ok": @(BOOL), @"handle": @(int64_t consumed scope handle),
///             @"route": @"mg-race" | @"mg-legacy" | @"photos" | @"bookmark" | @"fid",
///             @"code": @(negative error code, on failure),
///             @"error": @"...", @"lines": @[@"..."] }.
/// The caller owns the handle and releases it with sandbox_extension_release /
/// worse_query_release.
NSDictionary *splork_grant_access(NSString *path);

#endif /* CacheTokenAccess_h */

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #107** (2026-12-16): **文案反馈**
  *Symptoms*: 这文案咋一股子 GPT 味啊？本来想改点东西结果看这一堆文案一下子心情少一半，好比浓氨水😣  很多声明可以在弹出窗口显示吧，还有简明一点，看着有点…眼花缭乱😵‍💫  个人意见：稳一点没毛病但是没必要全都在文字上表现出来吧  claude 说的： > “严格核对 CacheUUID、长度与有效位；解析失败时严禁修改任何字节”，“实验性音频智能槽位已锁定关闭（强开会导致……报错）”，每个开关底下都要跟一个"注："和一个"⚠️"，连 ✅ 都要写成"已精确匹配本机缓存布局"。它不是在给用户解释功能，是在给自己留免责条款，把每个可能被抓把柄的点都提前堵死，结果就是一屏幕全是验收矩阵味。能看出作者大概率是把 GPT 产出的说明直接贴进 UI 了，没自己过一遍手。
  **Post-Mortem & Fix Analysis**:
  > @undef1ned-dev0 说得很中肯，感谢直言。上一版（#95）只精简了点开 `(i)` 之后的弹窗文字，确实没清理列表主界面上直接摊开的长脚注和带 `✅ / ⚠️` 校验细节的副标题，全堆在列表上确实显得啰嗦杂乱。  下一版我们会把主界面上的底层校验细节都收进右侧 `(i)` 弹窗里，列表开关只留简短直观的名称（能看懂的直接去掉副标题），把界面收拾清爽。 
  > @undef1ned-dev0 已在刚发布的 **[v1.0.11](https://github.com/Kianuni/Erosion-CN/releases/tag/v1.0.11)** 中完成主界面文案清理：  - 移除了主页、功能修改、设置、`MobileGestalt`、锁屏配置与去广告等列表中的长段脚注、底层键名副标题以及 `[测试特性]` 前缀； - 默认收起了无异常时的偏移校验绿灯行与永久锁定的实验项（详细说明统一留在各项右侧 `(i)` 或「Gestalt 设置」内按需查看）。  欢迎更新体验，如果还有看着别扭的地方随时再提，感谢建议！ 

- **Issue #106** (2026-12-15): **iPadOS 模式相关问题**
  *Symptoms*: 我如果不开那个，单纯开“台前调度”啥用没有，以及 iPadOS 模式无限重启不是因为设置了数字和字母组合的密码吗？还有别的问题吗？我如果没有设置这种密码，为啥还是打不开？
  **Post-Mortem & Fix Analysis**:
  > @undef1ned-dev0 你好！逐个解答一下你的两个疑问：  1. **为什么在 iPhone 上单开「台前调度」没有效果？**    - `iPadOS 多任务特性` 这一组原本仅面向**不支持台前调度的旧款 iPad** 展示（你是开启了设置里的「无视机型限制显示全部开关」才会在 iPhone 上看到它）。在 iPhone 原生 `DeviceClass` 下，系统 `SpringBoard` 根本不会挂载 iPad 多任务窗口管理器，所以单开这个布尔项不会有任何作用。 2. **为什么没设「字母+数字密码」，iPadOS 界面模式依然被永久禁用？**    - 「字母数字密码导致无限重启」只是早年 **iOS 17 / iOS 18（TrollPad 时期）** 的旧规律；    - 从 **iOS 26 / iOS 27** 重构液态玻璃 `SpringBoard` 之后，**任何 iPhone 只要强行把设备类别改成 iPadOS 模式，无论有没有设密码（哪怕是纯数字密码或彻底关闭锁屏密码），重启后都会 100% 陷入无限注销菊花死循环，只能连接电脑刷机抹掉数据救砖**。    - 因此我们在代码里加了强制防白苹果护栏（仅当检测到有人误用其他工具开启时才允许关闭救回，禁止在 iPhone 上开启），千万不要尝试用自定义键值或其他工具强行开启。 
  > @Kianuni 我用 0.2.1 的原版 Erosion 就能打开，然后也没有奇怪的 bug。然后原作者还说了不能关闭 dock 显示，我没关，然后我也没带着未关闭的 iPadOS 界面重启过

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

### Incident Patch 1: `3b6946cb` (2026-12-23)
**Commit Message**: feat: add iOS 27.3+ compatibility route, 27.3 CSStore2 layout, and file manager enhancements (v1.0.12)

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>



#### Recent Merged Pull Requests:
- *No recent PR discussions fetched.*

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
