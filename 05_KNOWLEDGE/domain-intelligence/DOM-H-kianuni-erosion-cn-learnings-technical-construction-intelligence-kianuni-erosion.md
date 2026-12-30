# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: kianuni-erosion-cn-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kianuni-erosion-cn-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T05:38:22.518Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kianuni-erosion-cn-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kianuni-erosion-cn-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T05:38:22.518Z`  
> **Learning ID**: `LEARN-EVO-kianuni-erosion-cn-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kianuni-erosion-cn-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kianuni-erosion-cn-learnings.md`  
> **Source**: github ([https://github.com/Kianuni/Erosion-CN](https://github.com/Kianuni/Erosion-CN))  
> **Source Version**: `171834ba`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T05:38:11.137Z  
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
> **Harvest Timestamp**: 2026-12-30T05:38:11.132Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Kianuni/Erosion-CN`
- **Description**: iOS / iPadOS 国行 Apple 智能、eSIM 与 MobileGestalt 系统配置工具箱（中英双语 · 防白苹果安全加固版） | Bootloop-Safe iOS / iPadOS MobileGestalt, Apple Intelligence & eSIM Toolbox (EN/ZH)
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 4013 stars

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
                        ? "[*] (wq) Sandbox access uses worse_query for containers, with hybrid Splork routing for /var/mobile/Library & Media."
                        : "[*] (wq) 容器路径使用 worse_query 通道，非容器 /var/mobile/Library 与 Media 自动混合走 Splork 通道。")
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
- **Issue #136** (2026-12-28): **iOS 27.3.1 无论使用AltStore还是iloader都报错-7没有App Group权限，但安装时已授予**
  *Symptoms*: 看#129 提到的说换个软件安装，尝试后也不行  AltStore安装的日志如下：  ```  [*] Erosion v1.0.19 (zh.44 汉化修复版) [*] 运行环境：iOS 27.3.1，设备标识符：iPhone18,3 (24C101) (wq) SecTask 读取到 1 个已签名 App Group (wq) 当前使用 App Group：group.com.jbdotparty.Erosion.WQ.JGGC753WWP [*] (splork) 当前系统已修复 worse_query，沙盒授权自动切换至 Splork (hotd0g) 兼容通道。 [cache] unified cache: os=27.3.1 mode=race groups=group.com.jbdotparty.Erosion.WQ.JGGC753WWP [hotd0g] dlopen VoiceShortcuts -> ok [hotd0g] dlopen LinkServices -> ok [hotd0g] dlopen LinkMetadata -> ok [hotd0g] dlopen WorkflowKit -> ok [hotd0g] dlopen FileProvider -> ok [hotd0g] interface built from REAL VCVoiceShortcutManagerXPCInterface [hotd0g] xpc_connect com.apple.siri.VoiceShortcuts.xpc -> resumed [hotd0g] connect: ready (gated control call skipped) [hotd0g] carrier bootstrap bookmark unavailable: NSCocoaErrorDomain 260 [hotd0g] carrier fallback anchor=/var/mobile/Containers/Data/Application/56D1601F-3F23-4FD3-8994-ADC0166BF474 blob=synthetic [cache] hotd0g parent grant ok=0 handle=-1 token=unknown url= error=未能完成该操作。操作不被允许 [cache] swap recovery cannot list /private/var/mobile/Containers/Shared/AppGroup: 未能打开文件“AppGroup”，因为你没有查看它的权限。 [cache] parentWrite symlink=1 errno=1 [cache] pending App Group swap recovery failed; refusing race and legacy fallback (splork) unified cache: os=27.3.1 mode=race groups=group.com.jbdotparty.Erosion.WQ.JGGC753WWP (splork) hotd0g parent grant ok=0 handle=-1 token=unknown url= error=未能完成该操作。操作不被允许 (splork) parentWrite symlink=1 errno=1 (splork) pending App Gr
  **Post-Mortem & Fix Analysis**:
  > 按 README 对 iOS 27.3+ 的签名要求，除了至少一个有效 App Group 之外，还要保留系统自带的「快捷指令」App，并且签名必须包含 `Siri` 权限（SideStore / AltStore / Feather 个人免费 Apple ID 自签默认支持；用全能签/轻松签/LCSign 这类证书签名要在 Bundle Identifier 里勾选「使用证书 Bundle ID」）。你的日志只确认读到了 1 个已签名 App Group，然后切到 Splork 通道报 -7，先检查快捷指令 App 是否还在系统里、以及当前签名描述文件里有没有 Siri entitlement；缺哪个补哪个后重新签名安装。如果都满足还报 -7，把完整的 AltStore/iLoader 日志（-7 前后几行）和签名工具版本贴到这里，应该是 27.3.1 的兼容问题需要作者跟进。 
  > https://github.com/huami1314/GestaltX/issues/287  绝了，按照这个方法就可以用了  > 问题出在 splork 抢 token 那步，系统服务 siriactionsd 直接拒了，allowConnection=0。更关键的是，日志里所有 carrier 都是 blob=synthetic（假的），没有一个 blob=real。因为 Mobile Documents 不存在，也就是 iCloud Drive 没开，拿不到真的 CloudDocs 书签，假 blob 一解析就被拒，要么解析回自己的 Documents 被丢掉。  > 解决方法，就一步：设置 → Apple ID → iCloud → 打开 iCloud Drive，再打开一次文件 App 里的 iCloud 云盘，强退 GestaltX，等 60 秒以上再点一次读取，一次就成功了！ 

- **Issue #135** (2026-12-25): **[询问] iOS 27.3.1 是否支持解除国行 eSIM 限制？**
  *Symptoms*: 你好，受近期披露的 CVE-2026-114015 漏洞影响（ https://linux.do/t/topic/3418278 ），继续停留在 iOS 27.2.1 的安全风险较高，因此正在考虑升级到 iOS 27.3.1。  想确认两点：  1. 当前版本是否已支持在 iOS 27.3.1 上解除国行 eSIM 限制？ 2. 升级系统前，是否需要先在 App 中执行“一键恢复原厂”，还原此前对 MobileGestalt 的修改，再进行系统升级？  感谢！ 
  **Post-Mortem & Fix Analysis**:
  > @ahjsrhj 两点说明如下：  1. 支持。当前 v1.0.19 在 iOS 27.3.1 上会自动切换至 Splork 兼容通道读写 MobileGestalt，内置物理 eUICC 芯片的国行机型（如 iPhone Air、国行 iPhone 18 系列）依然可以正常解除境外 eSIM 限制（国行 18 Pro / Pro Max 首次添加境外 eSIM 时仍需先拔出双实体卡槽冷重启，写完卡再插回实体卡）。另外留意一点，国行硬件升级到 27.3.1 后，系统相册的「高质量消除」会被主板国行硬件码本地拦截，Apple 智能默认策略也会切向本土千问分支。  2. 升级前建议先在 App 内点「一键恢复原厂」并手动关机冷重启（顺手用电脑完整备份一次更稳妥），然后再 OTA 升级到 27.3.1。升完后保持系统自带「快捷指令」App 未卸载，签名时确保包含 App Group 与 Siri 权限（SideStore / AltStore / Feather 个人免费 Apple ID 自签默认支持；全能签 / 轻松签等证书签名请展开 Bundle Identifier 并勾选「使用证书 Bundle ID」），安装 v1.0.19 重新应用即可。
  > 感谢回复，已更新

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

### Incident Patch 1: `b8d485c8` (2026-12-24)
**Commit Message**: fix: support /var/mobile/Library writes via local carrier swap, fix FPCarrier string crash, and fast-fail XPC 4097 (v1.0.18)

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +10/-0)
```diff
@@ -180,6 +180,11 @@
     - **修复 `/var/mobile/Library` 写入被硬编码前缀拦截（[#124](https://github.com/Kianuni/Erosion-CN/issues/124) / [#128](https://github.com/Kianuni/Erosion-CN/issues/128)）**：移除 `Hotd0gShim` 内 `hd_photos_grant` 仅放行 `Media` 与 `Containers` 的硬编码白名单，覆盖整个 `/private/var/mobile` 及 `Library/Preferences`、`Library/SpringBoard` 子路径，使普通自签环境下 `iOS 26.0 - 27.4 beta` 的「液态玻璃与帧率浮窗」与「桌面布局快照」均可正常写入；
     - **自定义广告监控项增量同步，告别重复全盘重扫发热（[#127](https://github.com/Kianuni/Erosion-CN/issues/127)）**：删除或从嗅探器添加自定义广告路径时，改为内存 `O(1)` 就地移除与单路径增量刷新，不再反复遍历全机所有应用容器。
 
+33. **接入本地载体书签置换打通 `/var/mobile/Library` 写入、修复缺失 `Siri` 权限证书闪退与 `4097` 锁卡死（`v1.0.18`）**
+    - **真正打通 `/var/mobile/Library` 读写授权（[#124](https://github.com/Kianuni/Erosion-CN/issues/124) / [#128](https://github.com/Kianuni/Erosion-CN/issues/128)）**：由于系统相册 `PhotosFileProvider` 自身沙盒仅包含 `Media` 与 `Containers` 权限、无法签发 `Library` 令牌，现参考上游 `jailbreakdotparty/Erosion`（`blob_swap`）改为使用应用本地 `Documents/.CarrierMarker_DoNotDelete` 载体书签置换获取 `/private/var/mobile/Library` 读写令牌（`Media` 与 `Containers` 恢复原四级相册通道），使 `iOS 26.0 - 27.4 beta` 的「液态玻璃与帧率浮窗」及「桌面布局快照」均可正常写入；
+    - **修复 `FPCarrier` 异常分支 `-[__NSCFString localizedDescription]` 闪退（[#126](https://github.com/Kianuni/Erosion-CN/issues/126)）**：修复 C/ObjC 层对字符串错误对象误调 `localizedDescription` 导致无 `Siri` 权限证书点进修改页即刻闪退的问题；
+    - **`VoiceShortcuts` `4097` 快速失败熔断与证书 `Siri` 权限诊断（[#129](https://github.com/Kianuni/Erosion-CN/issues/129) / [#124](https://github.com/Kianuni/Erosion-CN/issues/124)）**：当第三方付费证书缺少 `Siri` 权限或系统「快捷指令」App 被卸载导致 `VoiceShortcuts.xpc` 连接中断（`NSCocoaErrorDomain 4097`）时立即唤醒返回 `-8` 并熔断批量容器扫描（退出页面同步自动停扫，不再占锁卡住 `MobileGestalt`），弹窗明确引导恢复「快捷指令」App 或改用含 `Siri` 权限的证书 / SideStore 个人免费 Apple ID 自签。
+
 ---
 
 ## English
@@ -342,3 +347,8 @@
 32. **Fixed `PhotosFileProvider` Write Grant for `/var/mobile/Library` & Eliminated Full-Disk Rescans on Custom Ad Rule Edits (`v1.0.17`)**
     - **Fixed Hardcoded Prefix Rejection on `/var/mobile/Library` ([#124](https://github.com/Kianuni/Erosion-CN/issues/124) / [#128](https://github.com/Kianuni/Erosion-CN/issues/128))**: Expanded `hd_photos_grant` in `Hotd0gShim` from `Media` / `Containers` only to all `/private/var/mobile` subpaths (including `Library/Preferences` and `Library/SpringBoard`), enabling *Glass & Metal HUD* and *Home-Screen Icon Layout Snapshots* writes under standard sideload signatures across `iOS 26.0 - 27.4 beta`;
     - **Incremental In-Memory Sync for Custom Ad Watch Rules ([#127](https://github.com/Kianuni/Erosion-CN/issues/127))**: Removing or adding custom splash-ad paths now updates `AdCacheBlockerView` in-place / per-path instead of re-scanning all `200+` app containers on every edit.
+
+33. **Local Carrier Bookmark Swap for `/var/mobile/Library` Writes, `FPCarrier` Crash Fix & Missing-`Siri`-Entitlement `4097` Fast-Fail (`v1.0.18`)**
+    - **Working `/var/mobile/Library` Write Access via Local Carrier Bookmark ([#124](https://github.com/Kianuni/Erosion-CN/issues/124) / [#128](https://github.com/Kianuni/Erosion-CN/issues/128))**: Because `PhotosFileProvider`'s own sandbox covers only `Media` and `Containers`, `/private/var/mobile/Library` (used by *Glass & Metal HUD* and *Home-Screen Icon Layout Snapshots*) now uses a local `Documents/.CarrierMarker_DoNotDelete` carrier bookmark swap (adapted from upstream `jailbreakdotparty/Erosion` `blob_swap`, GPLv3) while restoring `PhotosFileProvider` strictly to `Media` and `Containers`;
+    - **Fixed `-[__NSCFString localizedDescription]` Crash in `FPCarrier` ([#126](https://github.com/Kianuni/Erosion-CN/issues/126))**: Guarded Objective-C error extraction against `NSString` error payloads so certificates lacking the `Siri` entitlement no longer crash when opening tweak pages on `iOS 27.3+`;
+    - **Fast-Fail Circuit Breaker & Clear Guidance for `NSCocoaErrorDomain 4097` ([#129](https://github.com/Kianuni/Erosion-CN/issues/129) / [#124](https://github.com/Kianuni/Erosion-CN/issues/124))**: Immediately wakes XPC waits, cancels background container scans (plus `.onDisappear` auto-stop so `MobileGestalt` is never starved on `exploitLock`), and alerts the user when a paid P12 certificate lacks the `Siri` entitlement or Apple's built-in *Shortcuts* app is uninstalled.
```

**File**: `Erosion.xcodeproj/project.pbxproj` (modified, +4/-4)
```diff
@@ -291,7 +291,7 @@
 				CLANG_ENABLE_MODULES = YES;
 				CODE_SIGN_ENTITLEMENTS = Erosion/Erosion.entitlements;
 				CODE_SIGN_STYLE = Automatic;
-				CURRENT_PROJECT_VERSION = 42;
+				CURRENT_PROJECT_VERSION = 43;
 				DEAD_CODE_STRIPPING = YES;
 				DEVELOPMENT_TEAM = "";
 				ENABLE_APP_SANDBOX = YES;
@@ -316,7 +316,7 @@
 				LD_RUNPATH_SEARCH_PATHS = "@executable_path/Frameworks";
 				"LD_RUNPATH_SEARCH_PATHS[sdk=macosx*]" = "@executable_path/../Frameworks";
 				MACOSX_DEPLOYMENT_TARGET = 26.2;
-				MARKETING_VERSION = 1.0.17;
+				MARKETING_VERSION = 1.0.18;
 				PRODUCT_BUNDLE_IDENTIFIER = com.jbdotparty.Erosion;
 				PRODUCT_NAME = "$(TARGET_NAME)";
 				REGISTER_APP_GROUPS = YES;
@@ -344,7 +344,7 @@
 				CLANG_ENABLE_MODULES = YES;
 				CODE_SIGN_ENTITLEMENTS = Erosion/Erosion.entitlements;
 				CODE_SIGN_STYLE = Automatic;
-				CURRENT_PROJECT_VERSION = 42;
+				CURRENT_PROJECT_VERSION = 43;
 				DEAD_CODE_STRIPPING = YES;
 				DEVELOPMENT_TEAM = "";
 				ENABLE_APP_SANDBOX = YES;
@@ -369,7 +369,7 @@
 				LD_RUNPATH_SEARCH_PATHS = "@executable_path/Frameworks";
 				"LD_RUNPATH_SEARCH_PATHS[sdk=macosx*]" = "@executable_path/../Frameworks";
 				MACOSX_DEPLOYMENT_TARGET = 26.2;
-				MARKETING_VERSION = 1.0.17;
+				MARKETING_VERSION = 1.0.18;
 				PRODUCT_BUNDLE_IDENTIFIER = com.jbdotparty.Erosion;
 				PRODUCT_NAME = "$(TARGET_NAME)";
 				REGISTER_APP_GROUPS = YES;
```

**File**: `Erosion/Exploits/CacheTokenAccess.m` (modified, +148/-54)
```diff
@@ -527,7 +527,7 @@ static BOOL MGMergeDirectoryContents(NSString *sourceDir, NSString *destDir) {
         if (rename(src.fileSystemRepresentation, dst.fileSystemRepresentation) != 0) {
             NSError *moveError = nil;
             if (![fm moveItemAtPath:src toPath:dst error:&moveError]) {
-                MLog([NSMutableArray array], @"restore move failed %@ -> %@: %@", src, dst, moveError.localizedDescription ?: @"unknown");
+                MLog([NSMutableArray array], @"restore move failed %@ -> %@: %@", src, dst, HDErrorText(moveError).length ? HDErrorText(moveError) : @"unknown");
                 allMoved = NO;
             }
         }
@@ -566,7 +566,7 @@ static BOOL MGRestoreSwapBackupInternal(NSString *containerPath, BOOL logRestore
             return YES;
         }
         MLog([NSMutableArray array], @"swap recovery restore failed %@ -> %@: %@", backup, containerPath,
-             moveError.localizedDescription ?: @"unknown");
+             HDErrorText(moveError).length ? HDErrorText(moveError) : @"unknown");
         return NO;
     }
     if (!S_ISDIR(containerSt.st_mode)) return NO;
@@ -595,7 +595,7 @@ static BOOL MGRecoverPendingSwapBackups(void) {
     NSArray<NSString *> *entries = [fm contentsOfDirectoryAtPath:kMGAppGroupParent error:&error];
     if (!entries) {
         MLog([NSMutableArray array], @"swap recovery cannot list %@: %@", kMGAppGroupParent,
-             error.localizedDescription ?: @"unknown");
+             HDErrorText(error).length ? HDErrorText(error) : @"unknown");
         return NO;
     }
     BOOL allOK = YES;
@@ -933,7 +933,12 @@ static int64_t MAAcquireToken(NSMutableArray<NSString *> *lines, NSMutableDictio
         info[@"parentGrant"] = @(ok);
         MLog(lines, @"hotd0g parent grant ok=%d handle=%lld token=%@ url=%@ error=%@", ok,
              (long long)parentHandle, grant[@"tokenClass"] ?: @"-", grant[@"url"] ?: @"-",
-             grant[@"error"] ?: @"-");
+             HDErrorText(grant[@"error"]).length ? HDErrorText(grant[@"error"]) : @"-");
+        if (HDXPCInterrupted()) {
+            info[@"error"] = HDXPCInterruptedError();
+            if (parentHandle >= 0) MGRelease(parentHandle);
+            return -1;
+        }
         // Always run crash recovery before probing/racing: if the previous process died
         // mid-swap the container root may still be a symlink or absent, and resolving it
         // through containermanagerd would canonicalize to the wrong path.
@@ -1045,7 +1050,7 @@ static BOOL MGPWriteAll(int fd, const void *buffer, size_t length) {
             MLog(lines, @"CacheUUID=%@ CacheExtra=%lu region=%@ product=%@",
                  info[@"cacheUUID"], (unsigned long)extra.count, info[@"regionCode"], info[@"productType"]);
         } else {
-            MLog(lines, @"plist parse failed: %@", error.localizedDescription ?: @"not a dictionary");
+            MLog(lines, @"plist parse failed: %@", HDErrorText(error).length ? HDErrorText(error) : @"not a dictionary");
         }
     }
     MGRelease(handle);
@@ -1117,7 +1122,7 @@ static BOOL MGPWriteAll(int fd, const void *buffer, size_t length) {
     id plist = [NSPropertyListSerialization propertyListWithData:original options:NSPropertyListMutableContainersAndLeaves format:NULL error:&error];
     if (![plist isKindOfClass:NSDictionary.class] ||
         ![((NSDictionary *)plist)[@"CacheExtra"] isKindOfClass:NSDictionary.class]) {
-        MLog(lines, @"MobileGestalt plist has no CacheExtra dictionary: %@", error.localizedDescription ?: @"");
+        MLog(lines, @"MobileGestalt plist has no CacheExtra dictionary: %@", HDErrorText(error));
         MGRelease(handle);
         return MGFinish(lines, info, NO);
     }
@@ -1129,7 +1134,7 @@ static BOOL MGPWriteAll(int fd, const void *buffer, size_t length) {
                                                                  format:NSPropertyListBinaryFormat_v1_0
                                                                 options:0 error:&error];
     if (!updated.length) {
-        MLog(lines, @"plist encode failed: %@", error.localizedDescription ?: @"");
+        MLog(lines, @"plist encode failed: %@", HDErrorText(error));
         MGRelease(handle);
         return MGFinish(lines, info, NO);
     }
@@ -1200,10 +1205,21 @@ static BOOL MGPWriteAll(int fd, const void *buffer, size_t length) {
 #pragma mark - Erosion-CN unified grant entry point
 
 static NSDictionary *SplorkFail(NSMutableDictionary<NSString *, id> *info,
-                                NSArray<NSString *> *lines, NSInteger code, NSString *error) {
+                                NSArray<NSString *> *lines, NSInteger code, id error) {
     info[@"ok"] = @NO;
     info[@"code"] = @(code);
-    info[@"error"] = error ?: @"";
+    info[@"error"] = HDErrorText(error);
+    info[@"lines"] = [lines copy];
+    return [info copy];
+}
+
+static NSDictionary *SplorkXPCInterrupted(NSMutableDictionary<NSString *, id> *info,
+                             
```

**File**: `Erosion/Exploits/Hotd0gShim.h` (modified, +9/-2)
```diff
@@ -30,6 +30,12 @@
 
 void hd_set_logger(void (^log)(NSString *line));
 
+/// Safe error text extraction for ObjC error dictionaries / blocks: never calls
+/// localizedDescription on a non-NSError value.
+NSString *HDErrorText(id value);
+BOOL HDXPCInterrupted(void);
+NSString *HDXPCInterruptedError(void);
+
 NSDictionary *hd_connect(void);
 NSDictionary *hd_grant(NSString *path);         // the bug: resolve a caller bookmark -> scope
 
@@ -39,7 +45,8 @@ NSDictionary *hd_read(NSString *path, unsigned long long offset, unsigned long l
 
 NSDictionary *hd_identity(void);
 
-NSDictionary *hd_fid_grant(NSString *path);     // LocalStorage route, fid=<inode>
-NSDictionary *hd_photos_grant(NSString *path);  // PhotosFileProvider route, relative traversal
+NSDictionary *hd_fid_grant(NSString *path);          // LocalStorage route, fid=<inode>
+NSDictionary *hd_photos_grant(NSString *path);       // PhotosFileProvider route, Media/Containers only
+NSDictionary *hd_local_carrier_grant(NSString *path); // local marker carrier swap, /var/mobile/Library
 
 #endif /* Hotd0gShim_h */
```

**File**: `Erosion/Exploits/Hotd0gShim.m` (modified, +413/-57)
```diff
@@ -93,6 +93,117 @@ static void L(NSString *fmt, ...) {
     return [path hasPrefix:@"/var/"] ? [@"/private" stringByAppendingString:path] : (path ?: @"");
 }
 
+/// Every ObjC error string must go through this helper. XPC blocks and dictionary
+/// error fields are not guaranteed to carry an NSError: calling -localizedDescription
+/// on an NSString (__NSCFString) raises an unrecognized-selector exception.
+NSString *HDErrorText(id value) {
+    if (!value) return @"";
+    if ([value isKindOfClass:NSError.class])
+        return [(NSError *)value localizedDescription] ?: @"";
+    if ([value isKindOfClass:NSString.class])
+        return (NSString *)value;
+    return [value description] ?: @"";
+}
+
+#pragma mark - XPC fast-fail waiters
+
+/// Tracks in-flight resolveBookmarkData: waits so an XPC connection interruption or
+/// remoteObjectProxy error handler can wake them immediately instead of burning the
+/// full timeout and retrying fallback channels.
+@interface HDXPCWaiter : NSObject
+@property (nonatomic, strong) dispatch_semaphore_t semaphore;
+@property (nonatomic, assign) BOOL signaled;
+@property (nonatomic, copy) NSString *errorText;
+@end
+@implementation HDXPCWaiter
+@end
+
+static NSLock *gXPCLock = nil;
+static NSMutableArray<HDXPCWaiter *> *gXPCWaiters = nil;
+static NSString *gXPCFatalError = nil;
+
+static NSLock *XPCLock(void) {
+    static dispatch_once_t once;
+    dispatch_once(&once, ^{
+        gXPCLock = [NSLock new];
+        gXPCWaiters = [NSMutableArray array];
+    });
+    return gXPCLock;
+}
+
+static BOOL HDIsXPC4097(id error) {
+    if ([error isKindOfClass:NSError.class]) {
+        NSError *e = (NSError *)error;
+        if (e.code == 4097 && ([e.domain isEqualToString:NSCocoaErrorDomain] ||
+                               [e.domain containsString:@"NSXPCConnection"])) return YES;
+    }
+    NSString *text = HDErrorText(error);
+    return [text containsString:@"4097"] || [text containsString:@"INTERRUPTED"];
+}
+
+static void HDXPCSignalWaiters(NSString *errorText, BOOL fatal) {
+    if (!errorText.length) errorText = @"VoiceShortcuts XPC error";
+    NSLock *lock = XPCLock();
+    [lock lock];
+    if (fatal && !gXPCFatalError.length) gXPCFatalError = [errorText copy];
+    NSMutableArray<HDXPCWaiter *> *newly = [NSMutableArray array];
+    for (HDXPCWaiter *waiter in gXPCWaiters) {
+        if (waiter.signaled) continue;
+        waiter.signaled = YES;
+        waiter.errorText = [errorText copy];
+        [newly addObject:waiter];
+    }
+    [lock unlock];
+    for (HDXPCWaiter *waiter in newly)
+        dispatch_semaphore_signal(waiter.semaphore);
+}
+
+static HDXPCWaiter *HDXPCWaiterNew(void) {
+    HDXPCWaiter *waiter = [HDXPCWaiter new];
+    waiter.semaphore = dispatch_semaphore_create(0);
+    waiter.errorText = @"";
+    return waiter;
+}
+
+static void HDXPCBeginWait(HDXPCWaiter *waiter) {
+    NSLock *lock = XPCLock();
+    [lock lock];
+    if (gXPCFatalError.length) {
+        waiter.signaled = YES;
+        waiter.errorText = gXPCFatalError;
+    } else {
+        [gXPCWaiters addObject:waiter];
+    }
+    [lock unlock];
+    if (waiter.signaled) dispatch_semaphore_signal(waiter.semaphore);
+}
+
+static NSString *HDXPCWaitEnd(HDXPCWaiter *waiter) {
+    NSLock *lock = XPCLock();
+    [lock lock];
+    [gXPCWaiters removeObjectIdenticalTo:waiter];
+    NSString *err = waiter.errorText ?: @"";
+    if (!err.length && gXPCFatalError.length) err = gXPCFatalError;
+    [lock unlock];
+    return err ?: @"";
+}
+
+BOOL HDXPCInterrupted(void) {
+    NSLock *lock = XPCLock();
+    [lock lock];
+    BOOL interrupted = gXPCFatalError.length > 0;
+    [lock unlock];
+    return interrupted;
+}
+
+NSString *HDXPCInterruptedError(void) {
+    NSLock *lock = XPCLock();
+    [lock lock];
+    NSString *err = gXPCFatalError ? [gXPCFatalError copy] : @"";
+    [lock unlock];
+    return err;
+}
+
 #pragma mark - read-only filesystem primitives
 
 static NSString *ModeString(mode_t m) {
@@ -338,13 +449,27 @@ static void LoadFrameworks(void) {
     L(real ? @"interface built from REAL VCVoiceShortcutManagerXPCInterface"
            : @"WARNING: real protocol absent, using local declaration");
     [gConn setRemoteObjectInterface:iface];
-    [gConn setInterruptionHandler:^{ L(@"!! INTERRUPTED"); }];
-    [gConn setInvalidationHandler:^{ L(@"!! INVALIDATED"); }];
+    [gConn setInterruptionHandler:^{
+        L(@"!! INTERRUPTED");
+        HDXPCSignalWaiters(@"NSCocoaErrorDomain 4097 (VoiceShortcuts XPC interrupted)", YES);
+    }];
+    [gConn setInvalidationHandler:^{
+        L(@"!! INVALIDATED");
+        HDXPCSignalWaiters(@"NSXPCConnection invalidated", NO);
+    }];
     [gConn resume];
     L(@"xpc_connect com.apple.siri.VoiceShortcuts.xpc -> resumed");
 
     gProxy = [gConn remoteObjectProxyWithErrorHandler:^(NSError *e) {
-        L(@"proxy error: %@ %ld %@", e.domain, (long)e.code, e.localizedDescription);
+        NSString *text = HDErrorText(e);
+        
```

**File**: `Erosion/Exploits/WorseQuerySwift.swift` (modified, +21/-2)
```diff
@@ -254,8 +254,22 @@ class WorseQuery {
             let ok = raw["ok"] as? Bool ?? false
             let handle = (raw["handle"] as? NSNumber)?.int64Value ?? -1
             let code = (raw["code"] as? NSNumber)?.int64Value ?? -5
-            res = (ok && handle >= 0) ? handle : code
-            if let lines = raw["lines"] as? [String], !lines.isEmpty {
+            let lines = raw["lines"] as? [String] ?? []
+            if ok && handle >= 0 {
+                res = handle
+            } else if code == -8 {
+                res = -8
+            } else {
+                let xpcInterrupted = lines.contains {
+                    $0.contains("!! INTERRUPTED") || $0.contains("carrier bootstrap failed")
+                }
+                if xpcInterrupted {
+                    res = -8
+                } else {
+                    res = code
+                }
+            }
+            if !lines.isEmpty {
                 for line in lines.prefix(40) {
                     print("(splork) \(line)")
                 }
@@ -300,6 +314,11 @@ class WorseQuery {
                     "Splork (hotd0g) 父容器授权失败：无法获得 App Group 共享父目录的写入权限。请确认侧载签名已保留 App Group 权限；如运行于 LiveContainer，请额外准备一个空的备用 App Group。",
                     "Splork (hotd0g) parent grant failed: no write access to the shared App Group parent. Confirm your sideload signature keeps the App Group entitlement; inside LiveContainer, provide an extra empty App Group."
                 )
+            case -8:
+                errorString = Bi(
+                    "VoiceShortcuts 通道连接被拒绝（NSCocoaErrorDomain 4097）：\n1. 全能签 / 轻松签 / LCSign 等证书签名：请在签名页点击展开「Bundle Identifier」，勾选「使用证书 Bundle ID」重新签名安装并删掉桌面旧图标（不勾选会走无 Siri 权限的通配符描述文件）；若勾选后仍报此错，说明该证书本身未含 Siri 权限，请改用 SideStore / AltStore / Feather 个人免费 Apple ID 自签；\n2. 请确认系统自带「快捷指令」App 未被卸载且至少打开过一次。",
+                    "VoiceShortcuts XPC connection interrupted (NSCocoaErrorDomain 4097):\n1. Paid certificate signers (全能签 / ESign / LCSign): expand 'Bundle Identifier' in signing settings, enable 'Use Certificate Bundle ID' (avoids wildcard profiles lacking Siri permission), reinstall, and remove the old app icon; if it still fails, your certificate lacks Siri capability, so sideload with a free personal Apple ID via SideStore / AltStore / Feather;\n2. Make sure Apple's built-in Shortcuts app is installed and has been opened once."
+                )
             case -255: errorString = L("目标路径不存在")
             default:
                 if res < 0 {
```

**File**: `Erosion/Tweaks/CacheCleaner/AdCacheBlockerView.swift` (modified, +20/-2)
```diff
@@ -1825,6 +1825,11 @@ struct AdCacheBlockerView: View {
                 scanAdFolders()
             }
         }
+        .onDisappear {
+            if isScanning {
+                stopScan()
+            }
+        }
     }
 
     @ViewBuilder
@@ -2125,7 +2130,9 @@ struct AdCacheBlockerView: View {
                 guard self.activeScanToken?.id == token.id else { return }
                 self.allEntries = finalEntries
                 self.scanCompletedCount = finalCompleted
-                self.hasCompletedInitialScan = true
+                if !token.isCancelled {
+                    self.hasCompletedInitialScan = true
+                }
                 self.isScanning = false
                 self.isStopping = false
             }
@@ -2436,8 +2443,19 @@ struct AdCacheBlockerView: View {
         }
 
         let wasActive = wq.hasActiveAccess(path: url.path)
-        guard wq.grantAccess(path: url.path, requireWrite: false).0 else {
+        let grantRes = wq.grantAccess(path: url.path, requireWrite: false)
+        guard grantRes.0 else {
             deniedContainers.insert(normPath)
+            if grantRes.1 == -8 {
+                cancelFlag.cancel()
+                let errBody = grantRes.2
+                DispatchQueue.main.async {
+                    Alertinator.shared.alert(
+                        title: Bi("证书缺少 Siri 权限或未装「快捷指令」", "Missing Siri Entitlement or Shortcuts App"),
+                        body: errBody
+                    )
+                }
+            }
             return nil
         }
         defer {
```

**File**: `Erosion/Tweaks/CacheCleaner/CacheCleanerView.swift` (modified, +17/-1)
```diff
@@ -375,6 +375,11 @@ struct CacheCleanerView: View {
                 scanCaches()
             }
         }
+        .onDisappear {
+            if isScanning {
+                stopScan()
+            }
+        }
     }
 
     private func confirmCleanSelected() {
@@ -549,8 +554,19 @@ struct CacheCleanerView: View {
 
         // Grant read access once per container and cache failures in deniedContainers
         let wasActive = wq.hasActiveAccess(path: url.path)
-        guard wq.grantAccess(path: url.path, requireWrite: false).0 else {
+        let grantRes = wq.grantAccess(path: url.path, requireWrite: false)
+        guard grantRes.0 else {
             deniedContainers.insert(normPath)
+            if grantRes.1 == -8 {
+                cancelFlag.cancel()
+                let errBody = grantRes.2
+                DispatchQueue.main.async {
+                    Alertinator.shared.alert(
+                        title: Bi("证书缺少 Siri 权限或未装「快捷指令」", "Missing Siri Entitlement or Shortcuts App"),
+                        body: errBody
+                    )
+                }
+            }
             return nil
         }
         defer {
```

---

### Incident Patch 2: `9a812269` (2026-12-23)
**Commit Message**: fix: prevent empty App Group crash on iOS 27.3+ and make MobileGestalt grant async (v1.0.13)

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +12/-0)
```diff
@@ -151,6 +151,12 @@
     - **句柄生命周期与路径防呆加固**：统一 `/var` 与 `/private/var` 沙盒路径规范化与句柄引用计数保护，并对 `27.3+` 下不可达的非 `MobileGestalt` `/var/containers` 系统目录做即时友好提示；侧载签名仅需保留至少一个有效 `App Group` 权限（LiveContainer 环境在 `27.3+` 下需额外配置一个空备用 `App Group`）；
     - **开源致谢与文档同步**：设置页新增 `lostfnm — hotd0g` 与 `huami1314 — Splork` 致谢，并同步更新 `README.md`、`README_EN.md` 与 `USAGE_GUIDE.md`。
 
+28. **修复无可用 App Group 签名时的 `MobileGestalt` 闪退与异步授权优化（`v1.0.13`）**
+    - **修复未勾选「使用证书 Bundle ID」时的空数组闪退**：修复在 `iOS 27.3 / 27.3.1 / 27.4 beta` 下当侧载签名未提供可用 `App Group` 共享容器时，进入 `MobileGestalt` 页面触发 `-[__NSArray0 addObject:]` 异常导致的直接闪退；新增前置 `App Group` 容器可用性预检并弹出明确的重签指引（全能签 / 轻松签请勾选「使用证书 Bundle ID」后重签安装并卸载旧图标）；
+    - **`MobileGestalt` 后台异步授权与备份版本号显示（[#121](https://github.com/Kianuni/Erosion-CN/issues/121)）**：将 `MobileGestalt` 页面首次沙盒授权移至后台异步执行并展示非阻塞加载状态，避免阻塞主线程；顶部「原厂安全备份」栏直接展示已备份的系统构建号（如 `24C101`），方便更换 Bundle ID 重签后直观确认跨卸载金库备份状态；
+    - **新增菜鸟视频开屏广告缓存锁死规则（[#120](https://github.com/Kianuni/Erosion-CN/issues/120)）**：为菜鸟（`com.cainiao.cnwireless`）补充 `Library/Caches/com.pinterest.CNSplashDiskCache.CNLaunchSplashVideoFileDiskCache` 视频开屏缓存拦截目录；
+    - **同步内置 `AppleFlow v1.0.5` 双版本分流规则**：补充 4 条对 `< 27.3` 与 `27.3+` 双向零副作用的 PCC / 资格备用域，不默认代理 `gs-loc-cn.apple.com` 与 `bag.itunes.apple.com`。
+
 ---
 
 ## English
@@ -284,3 +290,9 @@
       4. **Show & Highlight in Folder**: Locating an item from Deep Search or Top 100 Largest Files now opens its parent folder and auto-scrolls to highlight the target entry;
     - **Handle Lifecycle & Path Boundary Guardrails**: Unified `/var` vs `/private/var` path canonicalization with handle reference-count protection, and added instant clear notices for non-`MobileGestalt` `/var/containers` paths on `27.3+`; sideload signing only requires keeping at least one valid `App Group` entitlement (LiveContainer on `27.3+` requires an extra empty fallback `App Group`);
     - **Credits & Documentation**: Added `lostfnm — hotd0g` and `huami1314 — Splork` to Settings → Credits, and updated `README.md`, `README_EN.md`, and `USAGE_GUIDE.md`.
+
+28. **Fixed Missing-App-Group Crash on `iOS 27.3+` & Async `MobileGestalt` Grant (`v1.0.13`)**
+    - **Fixed `-[__NSArray0 addObject:]` Crash When Signed Without Usable App Group**: Fixed an instant crash when opening `MobileGestalt` on `iOS 27.3 / 27.3.1 / 27.4 beta` under signatures lacking an openable `App Group` container (e.g., certificate signers without *Use Certificate Bundle ID* enabled); added a fast pre-flight container check and clear bilingual resigning instructions instead of crashing;
+    - **Off-Main-Thread `MobileGestalt` Grant & Backup Build Display ([#121](https://github.com/Kianuni/Erosion-CN/issues/121))**: Moved initial `MobileGestalt` sandbox authorization off the main thread with an inline non-blocking progress indicator, and displayed the backed-up OS build number (e.g., `24C101`) directly in the *Factory Backup* row;
+    - **Added Cainiao Video Splash Ad Cache Rule ([#120](https://github.com/Kianuni/Erosion-CN/issues/120))**: Added `Library/Caches/com.pinterest.CNSplashDiskCache.CNLaunchSplashVideoFileDiskCache` for Cainiao (`com.cainiao.cnwireless`);
+    - **Synced Built-in `AppleFlow v1.0.5` Routing Rules**: Added 4 zero-side-effect PCC / eligibility alias domains compatible across both `< 27.3` and `27.3+`.
```

**File**: `Erosion.xcodeproj/project.pbxproj` (modified, +4/-4)
```diff
@@ -291,7 +291,7 @@
 				CLANG_ENABLE_MODULES = YES;
 				CODE_SIGN_ENTITLEMENTS = Erosion/Erosion.entitlements;
 				CODE_SIGN_STYLE = Automatic;
-				CURRENT_PROJECT_VERSION = 37;
+				CURRENT_PROJECT_VERSION = 38;
 				DEAD_CODE_STRIPPING = YES;
 				DEVELOPMENT_TEAM = "";
 				ENABLE_APP_SANDBOX = YES;
@@ -316,7 +316,7 @@
 				LD_RUNPATH_SEARCH_PATHS = "@executable_path/Frameworks";
 				"LD_RUNPATH_SEARCH_PATHS[sdk=macosx*]" = "@executable_path/../Frameworks";
 				MACOSX_DEPLOYMENT_TARGET = 26.2;
-				MARKETING_VERSION = 1.0.12;
+				MARKETING_VERSION = 1.0.13;
 				PRODUCT_BUNDLE_IDENTIFIER = com.jbdotparty.Erosion;
 				PRODUCT_NAME = "$(TARGET_NAME)";
 				REGISTER_APP_GROUPS = YES;
@@ -344,7 +344,7 @@
 				CLANG_ENABLE_MODULES = YES;
 				CODE_SIGN_ENTITLEMENTS = Erosion/Erosion.entitlements;
 				CODE_SIGN_STYLE = Automatic;
-				CURRENT_PROJECT_VERSION = 37;
+				CURRENT_PROJECT_VERSION = 38;
 				DEAD_CODE_STRIPPING = YES;
 				DEVELOPMENT_TEAM = "";
 				ENABLE_APP_SANDBOX = YES;
@@ -369,7 +369,7 @@
 				LD_RUNPATH_SEARCH_PATHS = "@executable_path/Frameworks";
 				"LD_RUNPATH_SEARCH_PATHS[sdk=macosx*]" = "@executable_path/../Frameworks";
 				MACOSX_DEPLOYMENT_TARGET = 26.2;
-				MARKETING_VERSION = 1.0.12;
+				MARKETING_VERSION = 1.0.13;
 				PRODUCT_BUNDLE_IDENTIFIER = com.jbdotparty.Erosion;
 				PRODUCT_NAME = "$(TARGET_NAME)";
 				REGISTER_APP_GROUPS = YES;
```

**File**: `Erosion/Exploits/CacheTokenAccess.m` (modified, +25/-16)
```diff
@@ -37,7 +37,9 @@ static void MLog(NSMutableArray<NSString *> *lines, NSString *format, ...) {
     NSLog(@"[cache] %@", line);
     fprintf(stdout, "[cache] %s\n", line.UTF8String ?: "");
     fflush(stdout);
-    [lines addObject:line];
+    if ([lines isKindOfClass:NSMutableArray.class]) {
+        [(NSMutableArray *)lines addObject:line];
+    }
 }
 
 typedef struct {
@@ -123,10 +125,10 @@ static xpc_object_t MGXPCArray(NSArray<NSString *> *groups) {
     NSMutableArray<NSString *> *tokens = [NSMutableArray array];
     gAPI.q_iter(query, ^int(void *object) {
         const char *path = gAPI.o_path ? gAPI.o_path(object) : NULL;
-        [paths addObject:path ? [NSString stringWithUTF8String:path] : @""];
+        [paths addObject:path ? ([NSString stringWithUTF8String:path] ?: @"") : @""];
         char *token = gAPI.c_tok ? gAPI.c_tok(object) : NULL;
         if (token) {
-            [tokens addObject:[NSString stringWithUTF8String:token]];
+            [tokens addObject:[NSString stringWithUTF8String:token] ?: @""];
             free(token);
         } else {
             [tokens addObject:@""];
@@ -349,7 +351,7 @@ static BOOL MGNeedsRace(void) {
             char build[32] = {0};
             size_t len = sizeof(build);
             if (sysctlbyname("kern.osversion", build, &len, NULL, 0) == 0) {
-                NSString *b = [NSString stringWithUTF8String:build];
+                NSString *b = [NSString stringWithUTF8String:build] ?: @"";
                 if ([b hasPrefix:@"24C503"]) return NO;
                 if ([b hasPrefix:@"24C"]) return YES;
             }
@@ -479,10 +481,10 @@ static BOOL MGTestParentWrite(NSMutableArray<NSString *> *lines) {
         gRaceGo = 1;
         gAPI.q_iter(query, ^int(void *object) {
             const char *path = gAPI.o_path ? gAPI.o_path(object) : NULL;
-            [paths addObject:path ? [NSString stringWithUTF8String:path] : @""];
+            [paths addObject:path ? ([NSString stringWithUTF8String:path] ?: @"") : @""];
             char *token = gAPI.c_tok ? gAPI.c_tok(object) : NULL;
             if (token) {
-                [tokens addObject:[NSString stringWithUTF8String:token]];
+                [tokens addObject:[NSString stringWithUTF8String:token] ?: @""];
                 free(token);
             } else {
                 [tokens addObject:@""];
@@ -525,7 +527,7 @@ static BOOL MGMergeDirectoryContents(NSString *sourceDir, NSString *destDir) {
         if (rename(src.fileSystemRepresentation, dst.fileSystemRepresentation) != 0) {
             NSError *moveError = nil;
             if (![fm moveItemAtPath:src toPath:dst error:&moveError]) {
-                MLog(@[], @"restore move failed %@ -> %@: %@", src, dst, moveError.localizedDescription ?: @"unknown");
+                MLog([NSMutableArray array], @"restore move failed %@ -> %@: %@", src, dst, moveError.localizedDescription ?: @"unknown");
                 allMoved = NO;
             }
         }
@@ -545,7 +547,7 @@ static BOOL MGRestoreSwapBackupInternal(NSString *containerPath, BOOL logRestore
     struct stat backupSt, containerSt;
     if (lstat(backup.fileSystemRepresentation, &backupSt) != 0) return YES;
     if (!S_ISDIR(backupSt.st_mode)) {
-        MLog(@[], @"swap backup is not a directory: %@", backup);
+        MLog([NSMutableArray array], @"swap backup is not a directory: %@", backup);
         return NO;
     }
     BOOL exists = lstat(containerPath.fileSystemRepresentation, &containerSt) == 0;
@@ -555,23 +557,23 @@ static BOOL MGRestoreSwapBackupInternal(NSString *containerPath, BOOL logRestore
     }
     if (!exists) {
         if (rename(backup.fileSystemRepresentation, containerPath.fileSystemRepresentation) == 0) {
-            if (logRestore) MLog(@[], @"swap recovery restored %@", containerPath);
+            if (logRestore) MLog([NSMutableArray array], @"swap recovery restored %@", containerPath);
             return YES;
         }
         NSError *moveError = nil;
         if ([[NSFileManager defaultManager] moveItemAtPath:backup toPath:containerPath error:&moveError]) {
-            if (logRestore) MLog(@[], @"swap recovery moved backup to %@", containerPath);
+            if (logRestore) MLog([NSMutableArray array], @"swap recovery moved backup to %@", containerPath);
             return YES;
         }
-        MLog(@[], @"swap recovery restore failed %@ -> %@: %@", backup, containerPath,
+        MLog([NSMutableArray array], @"swap recovery restore failed %@ -> %@: %@", backup, containerPath,
              moveError.localizedDescription ?: @"unknown");
         return NO;
     }
     if (!S_ISDIR(containerSt.st_mode)) return NO;
     BOOL merged = MGMergeDirectoryContents(backup, containerPath);
     if (!merged) return NO;
     [[NSFileManager defaultManager] removeItemAtPath:backup error:nil];
-    if (logRestore) MLog(@[], @"swap recovery merged backup into %@", containerPath);
+    if (logRestore) MLog([NSMutableArray array], @"swap recovery merged backup 
```

**File**: `Erosion/Exploits/Hotd0gShim.m` (modified, +12/-6)
```diff
@@ -357,6 +357,7 @@ static void LoadFrameworks(void) {
 }
 
 NSDictionary *hd_grant(NSString *path) {
+    path = path ?: @"";
     if (!gProxy) {
         NSDictionary *c = hd_connect();
         if (![c[@"ok"] boolValue])
@@ -450,7 +451,7 @@ static void LoadFrameworks(void) {
 
     return @{ @"ok": @(handle >= 0 || [after[@"listable"] boolValue] || [after[@"readable"] boolValue]),
               @"stage": @"done",
-              @"resolvedPath": resolved ?: path,
+              @"resolvedPath": resolved ?: (path ?: @""),
               @"tokenClass": cls,
               @"tokenBytes": @(scope.length),
               @"handle": @(handle),
@@ -471,7 +472,7 @@ static void LoadFrameworks(void) {
     size_t len = 0;
     if (sysctlbyname("kern.osversion", NULL, &len, NULL, 0) == 0 && len) {
         char *b = malloc(len);
-        if (b && sysctlbyname("kern.osversion", b, &len, NULL, 0) == 0) build = @(b);
+        if (b && sysctlbyname("kern.osversion", b, &len, NULL, 0) == 0) build = @(b) ?: @"";
         free(b);
     }
     return @{
@@ -531,6 +532,7 @@ static int64_t ConsumeScope(NSData *scope) {
 }
 
 static NSData *BookmarkFor(NSString *path, NSString **outErr) {
+    if (!path.length) { if (outErr) *outErr = @"empty path"; return nil; }
     NSError *e = nil;
     NSData *bm = [[NSURL fileURLWithPath:path] bookmarkDataWithOptions:0
                                        includingResourceValuesForKeys:nil
@@ -947,6 +949,7 @@ static BOOL FPCarrier(NSData **outBM, NSString **outBlob, NSString **outDomain)
 
 static NSDictionary *ProbeProviderDomainTimeout(NSString *prov, NSString *domOverride,
                                                 NSString *item, NSTimeInterval timeout) {
+    prov = prov ?: @""; item = item ?: @"";
     NSData *bm; NSString *blob, *dom;
     if (!FPCarrier(&bm, &blob, &dom))
         return @{ @"provider": prov, @"state": @"error", @"error": @"no carrier bookmark" };
@@ -1026,6 +1029,7 @@ static BOOL FPCarrier(NSData **outBM, NSString **outBlob, NSString **outDomain)
 static unsigned long long ResolveInodeByWalk(NSString *path);
 
 NSDictionary *hd_fid_grant(NSString *path) {
+    path = path ?: @"";
     if (!gProxy) hd_connect();
     NSDictionary<NSString *, NSNumber *> *map = BuildInoMap();
     NSNumber *ino = map[path];
@@ -1166,7 +1170,7 @@ static id ErrorValueDescription(id value) {
                 ? ErrorValueDescription(value) : ErrorValueDescription(value);
         }
         [chain addObject:@{
-            @"domain": current.domain,
+            @"domain": current.domain ?: @"",
             @"code": @(current.code),
             @"userInfo": info,
         }];
@@ -1190,6 +1194,7 @@ static id ErrorValueDescription(id value) {
 
 static NSDictionary *ReplyShapeResolveWithReplyTimeout(NSData *bm, NSString *label, NSData **outReply,
                                                         NSTimeInterval timeout, BOOL releaseScopes) {
+    label = label ?: @"";
     if (!bm.length) return @{ @"label": label, @"state": @"no-bookmark" };
     __block id wrapper = nil;
     __block NSData *reply = nil;
@@ -1217,7 +1222,7 @@ static id ErrorValueDescription(id value) {
         originalScope = [originalWrapper valueForKey:@"scope"];
         originalURL = [[originalWrapper valueForKey:@"url"] path];
     } @catch (NSException *ex) {
-        return @{ @"label": label, @"state": @"kvc-error", @"error": ex.reason };
+        return @{ @"label": label, @"state": @"kvc-error", @"error": ex.reason ?: @"" };
     }
 
     NSData *replyFPIDData = BMRecordFor(reply, 0x2070, NULL);
@@ -1299,7 +1304,7 @@ static id ErrorValueDescription(id value) {
     int beforeFD = expectedPath.length ? open(expectedPath.fileSystemRepresentation, O_RDONLY) : -1;
     int beforeError = beforeFD < 0 ? errno : 0;
     if (beforeFD >= 0) close(beforeFD);
-    NSMutableDictionary *row = [ReplyShapeResolve(forged, item) mutableCopy];
+    NSMutableDictionary *row = [[ReplyShapeResolve(forged, item) mutableCopy] ?: [NSMutableDictionary dictionary] mutableCopy];
     NSString *standardized = NormalizedPrivatePath([row[@"url"] stringByStandardizingPath]);
     BOOL urlMatches = expectedPath.length && [standardized isEqualToString:expectedPath];
     NSString *target = expectedPath.length ? expectedPath : row[@"url"];
@@ -1323,6 +1328,7 @@ static id ErrorValueDescription(id value) {
 }
 
 NSDictionary *hd_photos_grant(NSString *path) {
+    path = path ?: @"";
     NSString *mediaRoot = @"/private/var/mobile/Media";
     NSString *containersRoot = @"/private/var/mobile/Containers";
     NSString *canonical = NormalizedPrivatePath([path stringByStandardizingPath]);
@@ -1345,7 +1351,7 @@ static id ErrorValueDescription(id value) {
         return @{ @"ok": @NO, @"error": @"path must be under /private/var/mobile/Media or /private/var/mobile/Containers" };
     }
 
-    NSMutableDictionary *result = [TraversalResolve(carrier, blob, item, canonical) mutableCopy];
+    NSMutableDictionary *result = [[Traver
```

**File**: `Erosion/Exploits/WorseQuerySwift.swift` (modified, +171/-48)
```diff
@@ -51,6 +51,35 @@ class WorseQuery {
         return defaultGroup
     }
 
+    func hasOpenableAppGroup() -> Bool {
+        let defaultGroup = "group.com.jbdotparty.Erosion.WQ"
+        let bundleGroup = "group." + (Bundle.main.bundleIdentifier ?? "")
+        var candidates: [String] = []
+
+        if let task = SecTaskCreateFromSelf(nil),
+           let value = SecTaskCopyValueForEntitlement(task, "com.apple.security.application-groups" as CFString, nil),
+           let groups = value as? [String] {
+            for g in groups where g.hasPrefix("group.") && !candidates.contains(g) {
+                candidates.append(g)
+            }
+        }
+        if let fallbackGroups = Self.readMachOAppGroups() {
+            for g in fallbackGroups where g.hasPrefix("group.") && !candidates.contains(g) {
+                candidates.append(g)
+            }
+        }
+        for fallback in [bundleGroup, defaultGroup] where fallback.hasPrefix("group.") && !candidates.contains(fallback) {
+            candidates.append(fallback)
+        }
+
+        for candidate in candidates {
+            if fm.containerURL(forSecurityApplicationGroupIdentifier: candidate) != nil {
+                return true
+            }
+        }
+        return false
+    }
+
     // MARK: - Mach-O Embedded Entitlements Fallback (for third-party resigners)
 
     private static func readMachOAppGroups() -> [String]? {
@@ -203,76 +232,52 @@ class WorseQuery {
     }
     
     private let handleLock = NSLock()
-    private let exploitLock = NSLock()
+    private nonisolated let exploitLock = NSLock()
     private var activeHandles: [String: Int64] = [:]
 
-    private static func canonicalizeSandboxPath(_ raw: String) -> String {
-        let std = (raw as NSString).standardizingPath
-        if std == "/var" {
-            return "/private/var"
-        }
-        if std.hasPrefix("/var/") {
-            return "/private" + std
-        }
-        return std
-    }
-
-    func grantAccess(path: String, requireWrite: Bool = true) -> (Bool, Int64, String) {
-        if path.isEmpty {
-            return (false, 0, L("目标路径为空"))
-        }
-        let canonical = Self.canonicalizeSandboxPath(path)
-
-        handleLock.lock()
-        if let existing = activeHandles[canonical],
-           fm.isReadableFile(atPath: canonical) && (!requireWrite || fm.isWritableFile(atPath: canonical)) {
-            handleLock.unlock()
-            return (true, existing, "succeeded")
-        }
-        handleLock.unlock()
-
-        let usingSplork = isWorseQueryPatchedOS()
-        if usingSplork,
-           (canonical == "/private/var/containers" || canonical.hasPrefix("/private/var/containers/")),
-           !canonical.hasPrefix("/private/var/containers/Shared/SystemGroup/systemgroup.com.apple.mobilegestaltcache") {
-            let msg = Bi(
-                "当前系统版本（iOS 27.3+）仅支持 MobileGestalt 与 /var/mobile 应用数据及媒体目录，暂不支持访问其他 /var/containers 系统或安装包容器。",
-                "On iOS 27.3+, only MobileGestalt and /var/mobile app/media directories are supported; other /var/containers system or bundle paths are unavailable."
-            )
-            return (false, -6, msg)
-        }
+    private nonisolated static func invokeUnderlyingGrant(
+        canonical: String,
+        appGroup: String,
+        usingSplork: Bool,
+        isIOS26: Bool,
+        lock: NSLock
+    ) -> (res: Int64, route: String, detail: String?) {
         var res: Int64 = -5
         var splorkRoute = ""
         var splorkDetail: String?
 
-        exploitLock.lock()
+        lock.lock()
         if usingSplork {
-            // iOS 27.3 beta 2+ / 27.4+ (and 26.7.3+): worse_query is patched by Apple.
-            // Fall back to the Splork (hotd0g) sandbox route.
             let raw = splork_grant_access(canonical) as? [String: Any] ?? [:]
             splorkRoute = raw["route"] as? String ?? "splork"
             splorkDetail = raw["error"] as? String
             let ok = raw["ok"] as? Bool ?? false
             let handle = (raw["handle"] as? NSNumber)?.int64Value ?? -1
             let code = (raw["code"] as? NSNumber)?.int64Value ?? -5
-            if ok && handle >= 0 {
-                res = handle
-            } else {
-                res = code
-            }
+            res = (ok && handle >= 0) ? handle : code
             if let lines = raw["lines"] as? [String], !lines.isEmpty {
                 for line in lines.prefix(40) {
                     print("(splork) \(line)")
                 }
             }
             print("(splork) grant \(canonical) route=\(splorkRoute) ok=\(ok) result=\(res)" + (splorkDetail.map { " detail=\($0)" } ?? ""))
-        } else if canonical.contains("/var/mobile/Containers/Shared/AppGroup") && ProcessInfo.processInfo.operatingSystemVersion.majorVersion == 26 {
-            res = worse_query(canonical, group, true, false)
+        } else if canonical.contains("/var/mobile/Containers/Shared/AppGroup") && isIOS26 {
+     
```

**File**: `Erosion/Tweaks/CacheCleaner/AdCacheBlockerView.swift` (modified, +2/-1)
```diff
@@ -1209,7 +1209,8 @@ struct AdCacheBlockerView: View {
             ("Library/Caches/DoubanAdCache", "豆瓣开屏广告", "Douban Ad Cache")
         ],
         "com.cainiao.cnwireless": [
-            ("Library/Caches/com.pinterest.PINDiskCache.CNLaunchSplashFileDiskCache", "菜鸟开屏广告缓存 (CNLaunchSplash)", "Cainiao Launch Splash Cache")
+            ("Library/Caches/com.pinterest.PINDiskCache.CNLaunchSplashFileDiskCache", "菜鸟开屏广告缓存 (CNLaunchSplash)", "Cainiao Launch Splash Cache"),
+            ("Library/Caches/com.pinterest.CNSplashDiskCache.CNLaunchSplashVideoFileDiskCache", "菜鸟视频开屏广告缓存 (CNLaunchSplashVideo)", "Cainiao Launch Splash Video Cache")
         ]
     ]
 
```

**File**: `Erosion/Tweaks/CrossContainer/AppGroupHubView.swift` (modified, +11/-0)
```diff
@@ -306,14 +306,18 @@ struct AppGroupHubView: View {
         \(c2)
         DOMAIN,gspe1-ssl.ls.apple.com,\(policy)
         DOMAIN,api-siri-prod.apple.com,\(policy)
+        DOMAIN-SUFFIX,smp-device-content.apple.com,\(policy)
         DOMAIN-SUFFIX,issuer.apple.com,\(policy)
         DOMAIN-SUFFIX,ropes.apple.com,\(policy)
         DOMAIN,mask-api.icloud.com,\(policy)
+        DOMAIN,mask-api.fe2.apple-dns.net,\(policy)
         DOMAIN,mask.icloud.com,\(policy)
         DOMAIN,mask-h2.icloud.com,\(policy)
         DOMAIN-SUFFIX,app.apple.com,\(policy)
         DOMAIN-SUFFIX,apple-relay.apple.com,\(policy)
+        DOMAIN,apple-relay.mask.apple-dns.net,\(policy)
         DOMAIN-SUFFIX,apple-relay.cloudflare.com,\(policy)
+        DOMAIN,apple-carry-relay.cloudflare.com,\(policy)
         DOMAIN-SUFFIX,apple-relay.fastly-edge.com,\(policy)
         DOMAIN-SUFFIX,apple-relay.akamaized.net,\(policy)
         DOMAIN-SUFFIX,cp4.cloudflare.com,\(policy)
@@ -362,11 +366,14 @@ struct AppGroupHubView: View {
             - "+.issuer.apple.com"
             - "+.ropes.apple.com"
             - "mask-api.icloud.com"
+            - "mask-api.fe2.apple-dns.net"
             - "mask.icloud.com"
             - "mask-h2.icloud.com"
             - "+.app.apple.com"
             - "+.apple-relay.apple.com"
+            - "apple-relay.mask.apple-dns.net"
             - "+.apple-relay.cloudflare.com"
+            - "apple-carry-relay.cloudflare.com"
             - "+.apple-relay.fastly-edge.com"
             - "+.apple-relay.akamaized.net"
 
@@ -381,14 +388,18 @@ struct AppGroupHubView: View {
           \(sc2)
           - DOMAIN,gspe1-ssl.ls.apple.com,\(policy)
           - DOMAIN,api-siri-prod.apple.com,\(policy)
+          - DOMAIN-SUFFIX,smp-device-content.apple.com,\(policy)
           - DOMAIN-SUFFIX,issuer.apple.com,\(policy)
           - DOMAIN-SUFFIX,ropes.apple.com,\(policy)
           - DOMAIN,mask-api.icloud.com,\(policy)
+          - DOMAIN,mask-api.fe2.apple-dns.net,\(policy)
           - DOMAIN,mask.icloud.com,\(policy)
           - DOMAIN,mask-h2.icloud.com,\(policy)
           - DOMAIN-SUFFIX,app.apple.com,\(policy)
           - DOMAIN-SUFFIX,apple-relay.apple.com,\(policy)
+          - DOMAIN,apple-relay.mask.apple-dns.net,\(policy)
           - DOMAIN-SUFFIX,apple-relay.cloudflare.com,\(policy)
+          - DOMAIN,apple-carry-relay.cloudflare.com,\(policy)
           - DOMAIN-SUFFIX,apple-relay.fastly-edge.com,\(policy)
           - DOMAIN-SUFFIX,apple-relay.akamaized.net,\(policy)
           - DOMAIN-SUFFIX,cp4.cloudflare.com,\(policy)
```

**File**: `Erosion/Tweaks/MobileGestalt/GestaltView.swift` (modified, +75/-14)
```diff
@@ -38,8 +38,11 @@ struct GestaltView: View {
     @State private var hasLoadedInitialData = false
     @State private var hasPromptedBuildMismatch = false
     @State private var hasWriteAccess = false
+    @State private var isGrantingAccess = false
+    @State private var grantTask: Task<Void, Never>? = nil
     @State private var showBackupImporter = false
     @State private var dualVaultReady = false
+    @State private var savedBackupBuild = ""
 
     private struct MGDiffPreviewPayload: Identifiable {
         let id = UUID()
@@ -49,6 +52,16 @@ struct GestaltView: View {
     
     var body: some View {
         List {
+                if isGrantingAccess {
+                    Section {
+                        HStack(spacing: 10) {
+                            ProgressView()
+                            Text(Bi("正在获取 MobileGestalt 访问权限…", "Requesting MobileGestalt access..."))
+                                .font(.subheadline)
+                                .foregroundStyle(.secondary)
+                        }
+                    }
+                }
                 Section {
                     NavigationLink {
                         MGInspectorView(store: store)
@@ -75,7 +88,7 @@ struct GestaltView: View {
                         VStack(alignment: .leading, spacing: 2) {
                             Text(Bi("原厂安全备份", "Factory Backup"))
                                 .font(.subheadline.weight(.semibold))
-                            Text(dualVaultReady ? Bi("已备份（卸载重装不丢失）", "Saved (persists across reinstalls)") : Bi("已保存在本地", "Saved locally"))
+                            Text(factoryBackupSubtitle)
                                 .font(.caption2)
                                 .foregroundStyle(.secondary)
                         }
@@ -911,30 +924,78 @@ struct GestaltView: View {
                 if ogMachineName.isEmpty {
                     ogMachineName = machineName()
                 }
-                let isWritable = fm.isWritableFile(atPath: MGURL.fsGestaltURL.path)
-                if isWritable {
+                if fm.isWritableFile(atPath: MGURL.fsGestaltURL.path) {
                     hasWriteAccess = true
-                } else {
-                    let res = wq.grantAccess(path: MGURL.fsGestaltURL.deletingLastPathComponent().path)
+                    loadGestaltInitialStateIfNeeded()
+                    return
+                }
+                guard !isGrantingAccess else { return }
+                isGrantingAccess = true
+                let targetDir = MGURL.fsGestaltURL.deletingLastPathComponent().path
+                grantTask?.cancel()
+                grantTask = Task {
+                    let res = await wq.grantAccessAsync(path: targetDir)
+                    guard !Task.isCancelled else {
+                        isGrantingAccess = false
+                        return
+                    }
+                    isGrantingAccess = false
                     hasWriteAccess = res.0 || fm.isWritableFile(atPath: MGURL.fsGestaltURL.path)
                     if !hasWriteAccess {
                         if res.1 == -1 {
                             Alertinator.shared.alert(
-                                title: L("缺少 App Group 签名权限（result: -1）"),
-                                body: L("当前侧载签名工具剥离了 App Group 容器权限，导致只能读取而无法写入 MobileGestalt。\n\n请更换保留 App Groups 能力的工具重新签名安装（免费个人自签推荐 SideStore / AltStore / Impactor / iLoader；证书重签请确保描述文件勾选了 App Groups 权限，切勿使用默认剥离权限的 Sideloadly 免费签）。")
+                                title: Bi("缺少可用的 App Group 容器（result: -1）", "Missing Usable App Group Container (result: -1)"),
+                                body: Bi(
+                                    "当前侧载签名未提供可用的 App Group 共享容器，无法读写 MobileGestalt。\n\n• 全能签 / 轻松签等证书签名：请在签名设置中勾选「使用证书 Bundle ID」（使 Bundle ID 与证书描述文件内的 App Group 匹配）后重新签名安装，并卸载旧图标；\n• 免费个人自签：推荐使用 SideStore / AltStore / Feather / Impactor，切勿使用默认剥离权限的 Sideloadly 免费签。",
+                                    "No usable App Group shared container is available in this signature, so MobileGestalt cannot be modified.\n\n• Certificate signers (全能签 / ESign / GBox): enable 'Use Certificate Bundle ID' so the Bundle ID matches the certificate profile's App Group, reinstall, and delete the old app icon;\n• Free personal signing: use SideStore / AltStore / Feather / Impactor."
+                                )
                             )
                         } else {
                             Alertinator.shared.alert(title: L("获取 MobileGestalt 写入权限失败！"), body: L("错误码：\(res.1)（\(res.2)）。修改将无法保存生效，请尝试重启本应用后再试。"))
                         }
                     }
+                    loadGestaltInitialStateIfNeeded()
                 }
-                if !hasLoadedInitialData {
-                    hasLoadedInitialData = true
-                    store.mgCurrentDict = mgLoadData()
-                } else {
-                    dualVaultReady = mgHasSyncedSystemVault()
-                }
             }
+    
```

---

### Incident Patch 3: `b676c44e` (2026-12-28)
**Commit Message**: docs: document iCloud Drive requirement for iOS 27.3+ error -7

**File**: `README.md` (modified, +1/-0)
```diff
@@ -63,6 +63,7 @@
 - **iOS / iPadOS 27.0 – 27.2.1**、**27.3 beta 1**（`worse_query` 原生通道，完整支持所有功能，包括 `MobileGestalt` 读取与安全写入）
 - **iOS / iPadOS 27.3 beta 2+**、**27.3 正式版 / 27.3.x**、**27.4 beta**（自动切换 **Splork (hotd0g)** 兼容通道，支持 `MobileGestalt` 读写与 `/var/mobile` 应用数据、共享组及媒体目录访问；其他非 `MobileGestalt` 的 `/var/containers` 系统或安装包目录暂不支持）
   - ⚠️ **签名要求**：侧载签名时请确保保留至少一个有效 `App Group` 权限；在 `27.3+`（或访问 `/var/mobile/Library`）时需保留系统自带「快捷指令」App 且签名需包含 `Siri` 权限（SideStore / AltStore / Feather 个人免费 Apple ID 自签默认支持；使用全能签 / 轻松签 / LCSign 证书签名时，请点击展开 `Bundle Identifier` 并勾选 **「使用证书 Bundle ID」** 以启用显式描述文件权限，否则会因通配符无 Siri 权限报 `NSCocoaErrorDomain 4097`）。
+  - ⚠️ **iCloud 云盘要求（`27.3+` 报 `-7` 排障）**：若签名已包含 `App Group` 与 `Siri` 权限仍报 `-7`（日志出现 `carrier bootstrap bookmark unavailable: NSCocoaErrorDomain 260` 与 `blob=synthetic`），通常是手机未开启 iCloud 云盘导致缺少 `Mobile Documents` 书签目录。请前往 `设置 > Apple 账户 > iCloud` 开启 **「iCloud 云盘」**，再打开一次系统「文件」App 进入「iCloud 云盘」，强退重开 Erosion-CN 等待约 60 秒后重试（详见 [#136](https://github.com/Kianuni/Erosion-CN/issues/136)）。
   - ⚠️ **LiveContainer**：`27.3+` 上当前活跃容器受保护，若需在 LiveContainer 内运行，请额外准备一个空的备用 `App Group`。
   - ⚠️ **国行生成式功能限制（`27.3 beta 1` 及 `27.3 正式版`）**：写入与绝大多数功能正常，但国行（`CH/A`）硬件上**照片「高质量消除 / 扩图 / 重构」、相机 `SIRI` 等生成式云端功能会被系统本地拦截或切换为本土千问策略**（日志：`Eligibility returned no CN region policy on a CH region code device`），改 `MobileGestalt` 无法绕过，详见 FAQ Q6「情况 C」。需要这些功能请留在 / 降回 `27.2.x`。
 - **iOS / iPadOS 26.0 – 26.7.2**（部分支持：可使用锁屏壁纸、拨号键盘美化、锁屏底部签名文字与部分容器浏览；受底层沙盒限制，iOS 26 不支持写入系统 `MobileGestalt`）；**26.7.3+** 的沙盒访问同样自动切换至 Splork 通道。
```

**File**: `README_EN.md` (modified, +1/-0)
```diff
@@ -90,6 +90,7 @@ While it began as a Simplified Chinese fork, it has evolved into an engineering-
 - **iOS / iPadOS 27.0 – 27.2.1 & 27.3 beta 1**: Legacy `worse_query` route — full support (including `MobileGestalt` read/write and `CacheData` slot unlocks).
 - **iOS / iPadOS 27.3 beta 2+, 27.3 final / 27.3.x & 27.4 beta**: Automatically switches to the **Splork (hotd0g)** route for `MobileGestalt` read/write and `/var/mobile` app data, `AppGroup`, and media directory access (other non-`MobileGestalt` `/var/containers` system or bundle paths are unavailable).
   - ⚠️ **Signing requirement**: Keep at least one valid `App Group` entitlement; on `27.3+` (or for `/var/mobile/Library` tweaks), keep Apple's built-in *Shortcuts* app installed and ensure your signature includes the `Siri` entitlement (free personal Apple IDs via SideStore / AltStore / Feather work out of the box; in certificate signers like 全能签 / ESign / LCSign, expand `Bundle Identifier` and enable **Use Certificate Bundle ID** so the explicit profile with Siri capability is used instead of a wildcard profile).
+  - ⚠️ **iCloud Drive requirement (`-7` fix on `27.3+`)**: If signing already includes `App Group` and `Siri` entitlements yet MobileGestalt still fails with `-7` (log shows `carrier bootstrap bookmark unavailable: NSCocoaErrorDomain 260` and `blob=synthetic`), enable **iCloud Drive** under `Settings > Apple Account > iCloud`, open the built-in *Files* app and enter *iCloud Drive* once so `Mobile Documents` is initialized, force-quit Erosion-CN, wait ~60 seconds, and retry (see [#136](https://github.com/Kianuni/Erosion-CN/issues/136)).
   - ⚠️ **LiveContainer**: On `27.3+` the active container is protected; if running inside LiveContainer, prepare an additional empty fallback `App Group`.
   - ⚠️ **China (`CH/A`) generative limitation (`27.3 beta 1` and `27.3 final`)**: writes and most features work, but **generative cloud features (High-Quality Clean Up / Extend / Reframe, Camera `SIRI`) are blocked locally or switched to the local Qwen policy** (log: `Eligibility returned no CN region policy on a CH region code device`) and cannot be bypassed via MobileGestalt. Stay on / return to iOS 27.2.x if you need them. See FAQ #2.
 - **iOS / iPadOS 26.0 – 26.7.2**: Partial support (PosterBoard wallpapers, Keypad themes, Lock Screen footnote, container browser, and read-only diagnostics; iOS 26 sandbox blocks writing to `com.apple.MobileGestalt.plist`). Builds **26.7.3+** also switch sandbox access to the Splork route.
```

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


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. support /var/mobile/Library writes via local carrier swap, fix FPCarrier string 

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Kianuni/Erosion-CN. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b8d485c8`: support /var/mobile/Library writes via local carrier swap, fix FPCarrier string crash, and fast-fail XPC 4097 (v1.0.18). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
33. **接入本地载体书签置换打通 `/var/mobile/Library` 写入、修复缺失 `Siri` 权限证书闪退与 `4097` 锁卡死（`v1.0.18`）**
    - **真正打通 `/var/mobile/Library` 读写授权（[#124](https://github.com/Kianuni/Erosion-CN/issues/124) / [#128](https://github.com/Kianuni/Erosion-CN/issues/128)）**：由于系统相册 `PhotosFileProvider` 自身沙盒仅包含 `Media` 与 `Containers` 权限、无法签发 `Library` 令牌，现参考上游 `jailbreakdotparty/Erosion`（`blob_swap`）改为使用应用本地 `Documents/.CarrierMarker_DoNotDelete` 载体书签置换获取 `/private/var/mobile/Library` 读写令牌（`Media` 与 `Containers` 恢复原四级相册通道），使 `iOS 26.0 - 27.4 beta` 的「液态玻璃与帧率浮窗」及「桌面布局快照」均可正常写入；
    - **修复 `FPCarrier` 异常分支 `-[__NSCFString localizedDescription]` 闪退（[#126](https://github.com/Kianuni/Erosion-CN/issues/126)）**：修复 C/ObjC 层对字符串错误对象误调 `localizedDescription` 导致无 `Siri` 权限证书点进修改页即刻闪退的问题；
    - **`VoiceShortcuts` `4097` 快速失败熔断与证书 `Siri` 权限诊断（[#129](https://github.com/Kianuni/Erosion-CN/issues/129) / [#124](https://github.com/Kianuni/Erosion-CN/issues/124)）**：当第三方付费证书缺少 `Siri` 权限或系统「快捷指令」App 被卸载导致 `VoiceShortcuts.xpc` 连接中断（`NSCocoaErrorDomain 4097`）时立即唤醒返回 `-8` 并熔断批量容器扫描（退出页面同步自动停扫，不再占锁卡住 `MobileGestalt`），弹窗明确引导恢复「快捷指令」App 或改用含 `Siri` 权限的证书 / SideStore 个人免费 Apple ID 自签。


33. **Local Carrier Bookmark Swap for `/var/mobile/Li
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b8d485c8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
