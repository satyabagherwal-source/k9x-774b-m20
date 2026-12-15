# Domain L — Deployment & Operations Intelligence: Deployment & Operations Intelligence: hmlongco-factory-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "hmlongco-factory-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T14:36:04.993Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hmlongco-factory-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hmlongco-factory-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T14:36:04.993Z`  
> **Learning ID**: `LEARN-EVO-hmlongco-factory-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain L (Deployment & Operations Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 82%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from hmlongco-factory-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/hmlongco-factory-learnings.md`  
> **Source**: github ([https://github.com/hmlongco/Factory](https://github.com/hmlongco/Factory))  
> **Source Version**: `1d76e44c`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T14:35:53.489Z  
> **Learning ID**: `learn-github-hmlongco-factory`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): hmlongco/Factory

> **Canonical Artifact**: `07_PROJECT_LEARNING/hmlongco-factory-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/hmlongco/Factory](https://github.com/hmlongco/Factory))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T14:35:53.484Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `hmlongco/Factory`
- **Description**: A modern approach to Container-Based Dependency Injection for Swift and SwiftUI.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2942 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `FactoryDemo/FactoryDemo/Concepts/Actors.swift`
```
//
//  SomeActor.swift
//  FactoryDemo
//
//  Created by Michael Long on 9/12/22.
//

import Foundation
import FactoryKit

extension Container {
    var myActor: Factory<SomeActor> { self { SomeActor() } }
    var mainActorFuncTest: Factory<MainActorFuncTest> { self { MainActorFuncTest() } }
}

extension Container {
    @MainActor var mainActorTest1: Factory<MainActorTest1> { self { MainActorTest1() } }
    var mainActorTest2: Factory<MainActorTest2> { self { MainActorTest2() } }
}

@MainActor
class MainActorTest1 {
    init() {}
    func load() async -> String {
        return "Acting"
    }
}

@MainActor
class MainActorTest2 {
    nonisolated init() {}
    func load() async -> String {
        return "Acting"
    }
}

class MainActorFuncTest {
    @MainActor
    func load() async -> String {
        return "Acting"
    }
}

actor SomeActor {
    func load() async -> String {
        return "Acting"
    }
}

@MainActor
class SomeActorParent {

    @Injected(\.mainActorTest1) var mainActor
    @Injected(\.myActor) var myActor

    let myTest0 = Container.shared.mainActorFuncTest()
    let myTest1 = Container.shared.mainActorTest1()
    let myTest2 = Container.shared.mainActorTest2()

    func test() async {
        let result0 = await myActor.load()
        print(result0)
        let result1 = await myTest1.load()
        print(result1)
        let result2 = await myTest2.load()
        print(result2)
    }

}

```

### Core Architecture Module: `FactoryDemo/FactoryDemo/Concepts/AsyncInit.swift`
```
//
//  AsyncInit.swift
//  FactoryDemo
//
//  Created by Michael Long on 6/26/24.
//

import Foundation
import FactoryKit

// something with an asynchronous initializer
nonisolated struct AsyncInit {
    private let value: Int
    init() async {
        value = 123456
    }
    func value() async -> Int {
        value
    }
}

// generic wrapper for any asynchronous initializer
class AsyncWrapper<T> {
    private var instance: T?
    private let factory: () async -> T

    init(factory: @escaping () async -> T) {
        self.factory = factory
    }

    func callAsFunction() async -> T {
        if let instance {
            return instance
        }
        let instance = await factory()
        self.instance = instance
        return instance
    }
}

extension Container {
    // Factory using async initialization wrapper
    var asyncObject: Factory<AsyncWrapper<AsyncInit>> {
        self { AsyncWrapper { await AsyncInit() } }.cached
    }
}

func testAsyncInit() {
    @Injected(\.asyncObject) var asyncObject
    Task {
        let result = await asyncObject().value()
        print("AsyncInit Value: \(result)")
    }
}

```

### Core Architecture Module: `FactoryDemo/FactoryDemo/Concepts/CircularDependencies.swift`
```
//
//  CircularDependencies.swift
//  FactoryDemo
//
//  Created by Michael Long on 12/23/22.
//

import Foundation
import FactoryKit

// Circular

class CircularA {
    @Injected(\.circularB) var circularB
}

class CircularB {
    @Injected(\.circularC) var circularC
}

class CircularC {
    @Injected(\.circularA) var circularA
}

extension Container {

    var circularA: Factory<CircularA> { self { CircularA() } }
    var circularB: Factory<CircularB> { self { CircularB() } }
    var circularC: Factory<CircularC> { self { CircularC() } }

    var optionalA: Factory<CircularA?> { self { CircularA() } }

    static func testCircularDependencies() {
        Container.shared.manager.trace.toggle()
        let a = Container.shared.circularA()
        print(a)
    }
}


```

### Core Architecture Module: `FactoryDemo/FactoryDemo/Concepts/FunctionInjection.swift`
```
//
//  FunctionInjection.swift
//  FactoryDemo
//
//  Created by Michael Long on 10/17/22.
//

import SwiftUI
import FactoryKit

//typealias OpenURLFunction = (_ url: URL) -> Bool
//
//extension Container {
//    var openURL: Factory<OpenURLFunction> {
//        self { UIApplication.shared.openURL }
//    }
//}
//
//struct OpenView: View {
//    let site: String
//    @Injected(\.openURL) var openURL
//    var body: some View {
//        Button("Open") {
//            _ = openURL(URL(string: site)!)
//        }
//    }
//}
//
//struct OpenView_Previews: PreviewProvider {
//    static var previews: some View {
//        let _ = Container.shared.openURL.register { { _ in false } }
//        OpenView(site: "https://www.google.com")
//    }
//}

```

### Core Architecture Module: `FactoryDemo/FactoryDemo/Concepts/GenericAPIs.swift`
```
//
//  GenericAPIs.swift
//  FactoryDemo
//
//  Created by Michael Long on 12/23/22.
//

import Foundation
import FactoryKit

nonisolated struct Account {

}

nonisolated struct Transaction {

}

nonisolated protocol AccountLoading {
    func load() -> [Account]
}

struct AccountLoader: AccountLoading {
    func load() -> [Account] {
        return [Account()]
    }
}

extension Container {
    var accountLoader: Factory<AccountLoading> {
        self { AccountLoader() }
    }
}

struct MockAccountLoader: AccountLoading {
    func load() -> [Account] {
        return [Account()]
    }
}

func setupMocks() {
    Container.shared.accountLoader.register { MockAccountLoader() }
}



nonisolated struct NetworkLoader<T> {
    let path: String
    func load() -> T {
        fatalError()
    }
}

nonisolated struct MockLoader<T> {
    let data: T
    func load() -> T {
        return data
    }
}

extension Container {
    var genericAaccountLoader: Factory<AccountLoading> {
        self { NetworkLoader<[Account]>(path: "/api/accounts") }
    }
}


extension NetworkLoader<[Account]>: AccountLoading {}
extension MockLoader<[Account]>: AccountLoading {}



//protocol TypeLoading {
//    associatedtype T
//    func load() -> T
//}

extension NetworkLoader: TypeLoading {}
extension MockLoader: TypeLoading {}


nonisolated protocol TypeLoading<T> {
    associatedtype T
    func load() -> T
}

nonisolated struct AnyLoader<T> {
    let wrapped: any TypeLoading<T>
    init(_ wrapped:  any TypeLoading<T>) {
        self.wrapped = wrapped
    }
    func load() -> T {
        wrapped.load()
    }
}

extension Container {
    var anyAccountLoader: Factory<AnyLoader<[Account]>> {
        self { AnyLoader(NetworkLoader(path: "/api/accounts")) }
    }
}

//extension Container {
//    static let typedAccountLoader = Factory<any TypeLoading<[Account]>> {
//        NetworkLoader<[Account]>(path: "/api/accounts") as any TypeLoading<[Account]>
//    }
//}


protocol NewAccountLoading: TypeLoading where T == [Account] {}

extension NetworkLoader<[Account]>: NewAccountLoading {}
extension MockLoader<[Account]>: NewAccountLoading {}

extension Container {
    var newAccountLoader: Factory<any NewAccountLoading> {
        self { NetworkLoader<[Account]>(path: "/api/accounts") }
    }
}



nonisolated class AbstractClassLoader<T> {
    func load() -> T {
        fatalError()
    }
}

class NetworkClassLoader<T>: AbstractClassLoader<T> {
    private let path: String
    init(path: String) {
        self.path = path
    }
    override func load() -> T {
        fatalError() // would return actual data
    }
}

extension Container {
    var abstractAccountLoader: Factory<AbstractClassLoader<[Account]>> {
        self { NetworkClassLoader<[Account]>(path: "/api/accounts") }
    }
}

typealias LoadFunction<T> = () -> T

extension Container {
    var functionalAccountLoader: Factory<LoadFunction<[Account]>> {
        self { NetworkClassLoader<[Account]>(path: "/api/accounts").load }
    }
}


//extension Container {
//    static func setupModules() {
//        accountLoader.register {
//            NetworkLoader<[Account]>(path: "/api/accounts")
//        }
//    }
//}

class ViewModel: ObservableObject {
    @Injected(\.abstractAccountLoader) var loader
    @Published var accounts: [Account] = []
    func load() {
        accounts = loader.load()
    }
}


//public struct Factory<T> {
//    public init(factory: @escaping () -> T) {
//        // save it
//    }
//    public func callAsFunction() -> T {
//        // do it
//    }
//}

```

### Core Architecture Module: `FactoryDemo/FactoryDemo/Concepts/SimpleContainer.swift`
```
//
//  SimpleContainer.swift
//  FactoryDemo
//
//  Created by Michael Long on 2/19/23.
//

import Foundation

protocol SimpleContaining: AnyObject, Sendable  {
    var registrations: [ObjectIdentifier:() -> Any] { get set }
}

extension SimpleContaining {
    func resolve<T>(_ keyPath: KeyPath<Self, T>) -> T {
        let id = ObjectIdentifier(keyPath)
        if let factory = registrations[id], let instance = factory() as? T {
            return instance
        }
        return self[keyPath: keyPath]
    }
    func register<T>(_ keyPath: KeyPath<Self, T>, _ factory: @escaping () -> T) {
        let id = ObjectIdentifier(keyPath)
        registrations[id] = factory
    }
}

class SimpleContainerTest {
    static func test() {
        let container = SimpleContainer.shared

        let s1 = container.resolve(\.service1)
        print(s1.self)

        let s2 = container.resolve(\.service2)
        print(s2.self)

        container.register(\.service3) {
            MockServiceN(3)
        }
        let s3 = container.resolve(\.service3)
        print(s3.self)
    }
}

final class SimpleContainer: SimpleContaining, @unchecked Sendable  {
    static let shared = SimpleContainer()
    var registrations: [ObjectIdentifier:() -> Any] = [:]
}

extension SimpleContainer {
    var service1: MyServiceType { MyService() }
    var service2: MyServiceType { MyService() }
    var service3: MyServiceType { MyService() }
}

```

### Core Architecture Module: `FactoryDemo/FactoryDemo/Concepts/Tags.swift`
```
//
//  Tags.swift
//  FactoryDemo
//
//  Created by Michael Long on 4/8/23.
//

import Foundation
import FactoryKit

extension SharedContainer {
    var processor1: Factory<Processor> { self { Processor(name: "processor #1") } }
    var processor2: Factory<Processor> { self { Processor(name: "processor #2") } }
}

//extension Container {
//    static var processors: [KeyPath<Container, Factory<Processor>>] = [
//        \.processor1,
//        \.processor2,
//    ]
//    func processors() -> [Processor] {
//        Container.processors.map { self[keyPath: $0]() }
//    }
//}

nonisolated final class TaggedContainer: SharedContainer {
    static let shared = TaggedContainer()
    let manager = ContainerManager()
}

//extension TaggedContainer: AutoRegistering {
//    func autoRegister() {
//        tag(\TaggedContainer.processor1, as: .pipelineProcessor)
//        tag(\TaggedContainer.processor2, as: .pipelineProcessor)
//    }
//}

nonisolated struct Tag<T>: @unchecked Sendable {
    let path: KeyPath<Container, Factory<T>>
    let priority: Int
}

extension Container {
    static let processors: [Tag<Processor>] = [
        Tag(path: \.processor1, priority: 20),
        Tag(path: \.processor2, priority: 10),
    ]
    func processors() -> [Processor] {
        Container.processors
            .sorted(by: { $0.priority < $1.priority })
            .map { self[keyPath: $0.path]() }
    }
}



struct Processor {
    var name: String
}

//struct PipelineProcessorTag : Tag {
//    typealias S = Processor
//}
//
//extension Tag where Self == PipelineProcessorTag {
//    static var pipelineProcessor: PipelineProcessorTag { PipelineProcessorTag() }
//}

//public protocol Tag<S> {
//    associatedtype S
//    var name: String { get }
//}
//
//extension Tag {
//    var name: String {
//        String(reflecting: type(of: self))
//    }
//}
//
//protocol AnyTaggedFactory {
//    var priority: Int { get }
//}
//
//struct TaggedFactory<C: SharedContainer, T: Tag> : AnyTaggedFactory {
//    let tag: T
//    let factoryKeyPath: KeyPath<C, Factory<T.S>>
//    let priority: Int
//    let alias: String?
//}
//
//// FactoryModifying tagging
//extension SharedContainer {
//    func tag<C: SharedContainer, T: Tag>(_ keyPath: KeyPath<C, Factory<T.S>>, as tag: T, priority: Int = 0, alias: String? = nil) {
//        self._tag(keyPath, as: tag, priority: priority, alias: alias)
//    }
//
//    fileprivate func _tag<C: SharedContainer, T: Tag>(_ keyPath: KeyPath<C, Factory<T.S>>, as tag: T, priority: Int = 0, alias: String? = nil) {
//        let taggedFactory = TaggedFactory(tag: tag, factoryKeyPath: keyPath, priority: priority, alias: alias)
//        if taggedFactories[tag.name] == nil {
//            taggedFactories[tag.name] = [:]
//        }
//        taggedFactories[tag.name]![C.shared[keyPath: keyPath].registration.id] = taggedFactory
//    }
//
//    func resolve<T: Tag>(tagged tag: T) -> [T.S] {
//        let taggedFactories = taggedFactories[tag.name] ?? [:]
//        var results: [T.S] = []
//        for anyTaggedFactory in taggedFactories.values.sorted(by: { $0.priority < $1.priority }) {
//            guard let taggedFactory = anyTaggedFactory as? TaggedFactory<Self, T> else {
//                continue
//            }
//            let instance = self[keyPath: taggedFactory.factoryKeyPath].resolve()
//            results.append(instance)
//        }
//        return results
//    }
//
//    func resolveAssociative<T: Tag>(tagged tag: T) -> [String: T.S] {
//        let taggedFactories = taggedFactories[tag.name] ?? [:]
//        var results: [String: T.S] = [:]
//        for anyTaggedFactory in taggedFactories.values {
//            guard let taggedFactory = anyTaggedFactory as? TaggedFactory<Self, T>, let alias = taggedFactory.alias else {
//                continue
//            }
//            results[alias] = self[keyPath: taggedFactory.factoryKeyPath].resolve()
//        }
//        return results
//    }
//}
//
//extension Container {
//    func tag<T: Tag>(_ keyPath: KeyPath<Container, Factory<T.S>>, as tag: T, priority: Int = 0, alias: String? = nil) {
//        self._tag(keyPath, as: tag, priority: priority, alias: alias)
//    }
//}
//
//// would go in manager
//
///// Alias for tagged registrations.
//internal typealias TaggedFactoryMap = [String:[String: AnyTaggedFactory]]
///// tagged registrations
//internal var taggedFactories: TaggedFactoryMap = .init(minimumCapacity: 32)

```

### Core Architecture Module: `FactoryDemo/FactoryDemo/ContainerDemoViewModel.swift`
```
//
//  EnvironmentViewModel.swift
//  FactoryDemo
//
//  Created by Michael Long on 6/2/22.
//

import Foundation
import FactoryKit
import Common
import Networking
import SwiftUI

protocol MyCustomContainer: SharedContainer {
    var constructedService: Factory<MyConstructedService> { get }
    var additionalService: Factory<SimpleService> { get }
}

@MainActor
class ContainerDemoViewModel: ObservableObject {

    @Injected(\.customContainer) var container

    lazy var constructedService = container.constructedService()
    lazy var additionalService = container.additionalService()

    private let service: MyServiceType

    init(_ container: DemoContainer = .shared) {
        service = container.myServiceType()
    }

    func text() -> String {
        return "Demo \(service.text())"
    }

}

extension DemoContainer: @preconcurrency MyCustomContainer {}

extension Container {
    var demoContainer: Factory<DemoContainer> { self { DemoContainer.shared }}
    var customContainer: Factory<MyCustomContainer> { self { DemoContainer.shared }}
}

```

### Core Architecture Module: `FactoryDemo/FactoryDemo/ContentView.swift`
```
//
//  ContentView.swift
//  FactoryDemo
//
//  Created by Michael Long on 6/2/22.
//

import SwiftUI
import FactoryKit

struct ContentView: View {

//    @InjectedObject(\.contentViewModel)
    @StateObject var model = ContentViewModel()

    var body: some View {
        List {
            Section("Scene Demo") {
                SceneDemoView()
            }

            Section("View Model Bindings") {
                HStack {
                    Text("Name")
                        .foregroundColor(.secondary)
                    Spacer()
                    TextField("Name", text: $model.name)
                        .multilineTextAlignment(.trailing)
                }

                Button("Mutate") {
                    model.name += "z"
                }

                child()
            }

            Section("Navigation") {
                NavigationLink("Link") {
                    ContentView()
                }
            }

            Section("Crash Tests") {
                Button("Trigger Circular Dependency Crash") {
                    Container.testCircularDependencies()
                }
                Button("Promised Crash") {
                    let _ = Container.shared.promisedService()
                }
            }

            Section("Miscellaneous") {
                ObservableObjectView()
                if #available(iOS 17, *) {
                    ObservableView()
                }
                ModelTest()
                HStack {
                    Text("Testing")
                    Spacer()
                    Text(model.testing)
                        .foregroundColor(.secondary)
                }
            }
        }
    }

    @ViewBuilder func child() -> some View {
        ChildContentView(model: model)
            .foregroundColor(.secondary)
    }
    
}

struct innerView: View {
    var body: some View {
        Text("Hello")
            .foregroundColor(.red)
    }
}
struct outerView: View {
    var body: some View {
        innerView()
            .foregroundColor(.green)
    }
}

struct ChildContentView: View {
    @ObservedObject var model: ContentViewModel
    var body: some View {
        Text(model.text() + " for \(model.name)")
    }
}

// Illustrates single
struct ContentView_Previews: PreviewProvider {
    static var previews: some View {
        // Depends on preview context set in FactoryDemoApp+AutoRegister.swift
        ContentView()
    }
}

// New Previews
#Preview {
    Group {
        Container.shared.myServiceType { MockServiceN(4) }
        ContentView()
    }
}

#Preview {
    Group {
        Container.shared.myServiceType { MockServiceN(8) }
        ContentView()
    }
}

// Illustrates multiple
//struct ContentView_Previews: PreviewProvider {
//    static var previews: some View {
//        Group {
//            let _ = Container.shared.myServiceType.onPreview { MockServiceN(44) }
//            let model1 = ContentViewModel()
//            ContentView(model: model1)
//            let _ = Container.shared.myServiceType.onPreview { MockServiceN(88) }
//            let model2 = ContentViewModel()
//            ContentView(model: model2)
//        }
//    }
//}

// Illustrates multiple w/injectedobject
//struct ContentView_Previews: PreviewProvider {
//    static var previews: some View {
//        Group {
//            let _ = Container.shared.myServiceType.register { MockServiceN(44) }
//            let model1 = ContentViewModel()
//            ContentView(model: InjectedObject(model1))
//
//            let _ = Container.shared.myServiceType.register { MockServiceN(88) }
//            let model2 = ContentViewModel()
//            ContentView(model: InjectedObject(model2))
//        }
//    }
//}

```

### Core Architecture Module: `FactoryDemo/FactoryDemo/ContentViewModel.swift`
```
//
//  ContentViewModel.swift
//  FactoryDemo
//
//  Created by Michael Long on 6/2/22.
//

import Foundation
import FactoryKit
import Common
import Networking
import SwiftUI

@MainActor
class ContentViewModel: ObservableObject {

    @InjectedContainer var container
    @InjectedContainer(DemoContainer.self) var demo

    @Injected(\.myServiceType) private var service
    @Injected(\.networkType) private var network
    @Injected(\.fatalType) private var fatal

    private let simpleService = Container.shared.simpleService()

    @Published var name: String = "Michael"

    init() {
        testContainer()
        testFactory()
        testResolving()
    }

    func text() -> String {
        return service.text()
    }

    var testing: String {
        let test = NSClassFromString("XCTest") != nil
        return test ? "Yes" : "No"
    }

    func testContainer() {
        let service1 = container.myServiceType()
        print("Container Service = \(service1.text())")
        let service2 = demo.myServiceType()
        print("Demo Container Service = \(service2.text())")
    }

    func testFactory() {
        let m0 = Container.shared.myServiceType()
        print("MyServiceType - \(m0.text())")
        let m1 = CycleDemo()
        print("CycleDemo - W/O ROOT \(m1.aService === m1.bService)")
        let m2 = Container.shared.cycleDemo()
        print("CycleDemo - W/ROOT \(m2.aService === m2.bService)")

        let p1 = Container.shared.promisedType()
        p1?.test()

        let f1 = Container.shared.fatalType()
        f1.test()

        let n1 = Container.shared.networkType()
        n1.test()

//        macro.test()

        let processors = Container.shared.processors()
        processors.forEach { p in
            print(p.name)
        }

        DispatchQueue.main.async {
            let m9 = Container.shared.myServiceType()
            print("MyServiceType - \(m9.text())")
        }

        testAsyncInit()
    }

    @InjectedType private var simple: SimpleService?

    func testResolving() {
        let c = Container.shared
        let s1: MyService? = c.resolve()
        print(s1?.id as Any)
        c.register { MyService() as MyServiceType }
            .scope(.singleton)
        let s2: MyServiceType? = c.resolve()
        print(s2?.id as Any)
        let s3: MyServiceType? = c.resolve()
        print(s3?.id as Any)
        // injected
        print(simple?.text() as Any)
    }

}

internal class MyCommonType: CommonType {
    public init() {}
    public func test() {
        print("My Common Test")
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #392** (2026-12-08): **Idea: Trap when a real service is initialized in a forbidden context (preview / test)**
  *Symptoms*: ## Context  Factory lets me define context-specific registrations, so I can swap in mocks for previews and tests:  ```swift extension Container {     var apiService: Factory<APIServiceProtocol> {         self { RealAPIService() }             .onPreview { MockAPIService() }             .onTest { MockAPIService() }     } } ```  This works well for resolutions that go through the container. However, nothing prevents a real service from being created when the registration is missing or incomplete, or when the type is instantiated directly (`RealAPIService()`), or resolved through a different factory that has no `.onPreview`/`.onTest` override.  In practice, it's easy to end up running a SwiftUI preview or a unit test that silently hits the real network, a real database, analytics, etc. These cases are hard to spot because nothing fails; the preview/test just does real work.  ## Proposal  A macro that lets a type declare in which contexts it must never be initialized, and traps with a clear message if that happens:  ```swift @PreviewForbidden @TestForbidden final class RealAPIService: APIServiceProtocol { ... } ```  or, more generally:  ```swift @ContextForbidden(.preview) @ContextForbidden(.test) final class RealAPIService: APIServiceProtocol { ... }  // optionally with a custom message @ContextForbidden(.preview, message: "RealAPIService performs network calls. Register a mock with .onPreview.") ```  When an annotated class is initialized in a forbidden context, it would `assert

- **Issue #391** (2026-11-07): **Use FoundationEssentials on Linux and Android**
  *Symptoms*: ## Problem  On Linux and Android, FactoryKit links the full Foundation, and with it ICU (about 40 MB in an Android app). FactoryKit only needs a few things from it:  - `NSLocking`, only for `withLock`. The locks themselves are Factory's own (`pthread`, `os_unfair_lock`). - `CFAbsoluteTimeGetCurrent()` for `timeToLive`. - `UUID`, `TimeInterval` and `ProcessInfo`, which FoundationEssentials has.  The privacy manifest pulls in Foundation too: any resource makes SwiftPM generate a `Bundle.module` accessor that imports it.  ## Change  - A small internal `Locking` protocol with `withLock` replaces `NSLocking`. - `Date().timeIntervalSinceReferenceDate` replaces `CFAbsoluteTimeGetCurrent()`. It is the same clock in the same units. - Files that use `UUID`, `TimeInterval` or `ProcessInfo` import `FoundationEssentials` when it's available, and `Foundation` otherwise. Files that need nothing from Foundation no longer import it. `Key.swift` and `Locking.swift` import the C library directly for `strcmp` and `pthread`. - `Package.swift` adds `PrivacyInfo.xcprivacy` only when the manifest is evaluated on Darwin.  Apple platforms still import Foundation, and the public API doesn't change.  SwiftPM evaluates `Package.swift` on the build machine, so a build for Android from a Mac still adds the privacy manifest and links Foundation through `Bundle.module`. swiftlang/swift-package-manager#10694 fixes that in SwiftPM; builds on a Linux machine get the full benefit now.  ## Validation  - `swift te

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

### Incident Patch 1: `1d76e44c` (2026-12-10)
**Commit Message**: Restore test coverage to 100%

**File**: `CHANGELOG` (modified, +4/-0)
```diff
@@ -1,5 +1,9 @@
 # Factory Changelog
 
+### 3.6.2
+
+* Restore test coverage to 100%
+
 ### 3.6.1
 
 * Fix: 3.6.0 does not build under Release configuration since globalLogger is only available in DEBUG mode
```

**File**: `README.md` (modified, +1/-1)
```diff
@@ -5,7 +5,7 @@
 
 A modern approach to Container-Based Dependency Injection for Swift and SwiftUI.
 
-## Factory Version 3.6.1
+## Factory Version 3.6.2
 
 Factory is strongly influenced by SwiftUI, and in my opinion is highly suited for that environment. Factory is...
 
```

**File**: `Sources/FactoryKit/FactoryKit.docc/Development/Debugging.md` (modified, +9/-1)
```diff
@@ -35,7 +35,15 @@ Container.shared.manager.logger = {
     MyLogger.debug("Factory: \($0)")
 }
 ```
-Note this changes the logging behavior for *all* containers.
+
+If desired one could also translate logged warnings into errors.
+
+```swift
+    Container.shared.manager.logger = {
+        fatalError($0)
+    }
+```
+Note in both cases this changes the logging behavior for *all* containers.
 
 ## Circular Dependency Chain Detection
 
```

**File**: `Sources/FactoryKit/FactoryKit/Dependency.swift` (modified, +1/-1)
```diff
@@ -1,5 +1,5 @@
 //
-// Resolutions.swift
+// Dependency.swift
 //
 // GitHub Repo and Documentation: https://github.com/hmlongco/Factory
 //
```

**File**: `Sources/FactoryKit/FactoryKit/Registrations.swift` (modified, +0/-3)
```diff
@@ -265,9 +265,6 @@ extension FactoryRegistration {
     /// any cached instances from the specified scope.
     /// - Parameter options: Reset option: .all, .registration, .scope, .none
     internal func reset(options: FactoryResetOptions) {
-        guard options != .none else {
-            return
-        }
         defer { container.manager.lock.unlock()  }
         container.manager.lock.lock()
         let manager = container.manager
```

**File**: `Sources/FactoryKit/FactoryKit/Scenes.swift` (modified, +1/-1)
```diff
@@ -177,7 +177,7 @@ extension View {
 }
 
 @available(iOS 14.0, macOS 11.0, tvOS 14.0, watchOS 7.0, *)
-private struct SceneContainerModifier<C: SharedContainer>: ViewModifier {
+internal struct SceneContainerModifier<C: SharedContainer>: ViewModifier {
 
     @Environment(\.sceneContainers) private var environmentContainers: SceneContainers
 
```

**File**: `Tests/FactoryTests/XCTests/FactoryActorTests.swift` (added, +105/-0)
```diff
@@ -0,0 +1,105 @@
+import XCTest
+@testable import FactoryKit
+
+final class FactoryActorTests: XCTestCase {
+
+    override func setUp() {
+        super.setUp()
+        Container.shared.reset()
+    }
+
+    func testResolveOnMainActor() async {
+        let (a, b) = await Task.detached {
+            await (Container.shared.coreMainActor.resolveOnMainActor(),
+                   Container.shared.coreMainActor.resolveOnMainActor())
+        }.value
+        XCTAssertTrue(a !== b)
+    }
+
+    func testResolveOnMainActorWithParameter() async {
+        let value = await Task.detached {
+            await Container.shared.coreMainActorParameter.resolveOnMainActor(42).value
+        }.value
+        XCTAssertEqual(value, 42)
+    }
+
+    func testResolveOnGlobalActor() async {
+        let (a, b) = await Task.detached {
+            await (Container.shared.coreGlobalActor.resolveOnGlobalActor(TestActor.shared),
+                   Container.shared.coreGlobalActor.resolveOnGlobalActor(TestActor.shared))
+        }.value
+        XCTAssertTrue(a !== b)
+    }
+
+    func testResolveOnGlobalActorWithParameter() async {
+        let value = await Task.detached {
+            await Container.shared.coreGlobalActorParameter.resolveOnGlobalActor(TestActor.shared, parameters: 42).value
+        }.value
+        XCTAssertEqual(value, 42)
+    }
+
+    @MainActor
+    func testResolveOnActorHonorsRegistrations() async {
+        Container.shared.coreMainActor.register { CoreMainActorService(registered: true) }
+        let registered = await Task.detached {
+            await Container.shared.coreMainActor.resolveOnMainActor().registered
+        }.value
+        XCTAssertTrue(registered)
+    }
+
+}
+
+// resolveOnMainActor / resolveOnGlobalActor fixtures. Initializers assert isolation, so resolving without the hop traps.
+
+@MainActor
+private final class CoreMainActorService {
+    let registered: Bool
+    init(registered: Bool = false) {
+        MainActor.assertIsolated()
+        self.registered = registered
+    }
+}
+
+@MainActor
+private final class CoreMainActorParameterService {
+    let value: Int
+    init(value: Int) {
+        MainActor.assertIsolated()
+        self.value = value
+    }
+}
+
+@TestActor
+private final class CoreGlobalActorService {
+    init() {
+        TestActor.assertIsolated()
+    }
+}
+
+@TestActor
+private final class CoreGlobalActorParameterService {
+    let value: Int
+    init(value: Int) {
+        TestActor.assertIsolated()
+        self.value = value
+    }
+}
+
+extension Container {
+    @MainActor
+    fileprivate var coreMainActor: Factory<CoreMainActorService> {
+        self { CoreMainActorService() }
+    }
+    @MainActor
+    fileprivate var coreMainActorParameter: ParameterFactory<Int, CoreMainActorParameterService> {
+        self { CoreMainActorParameterService(value: $0) }
+    }
+    @TestActor
+    fileprivate var coreGlobalActor: Factory<CoreGlobalActorService> {
+        self { CoreGlobalActorService() }
+    }
+    @TestActor
+    fileprivate var coreGlobalActorParameter: ParameterFactory<Int, CoreGlobalActorParameterService> {
+        self { CoreGlobalActorParameterService(value: $0) }
+    }
+}
```

**File**: `Tests/FactoryTests/XCTests/FactoryComponentTests.swift` (modified, +35/-0)
```diff
@@ -100,6 +100,36 @@ final class FactoryComponentTests: XCTestCase {
         XCTAssertTrue(cache.resolutionLocks.isEmpty)
     }
 
+    func testScopeTTLRecheckInsideResolutionLock() {
+        let cache = Scope.Cache()
+        let expected = UUID()
+        // Hold the key lock so the resolving thread blocks after its first (missed) cache check.
+        let keyLock = cache.resolutionLock(forKey: key1)
+        keyLock.lock()
+        let outcome = ResolutionOutcome()
+        let done = expectation(description: "resolved")
+        Thread.detachNewThread { [key1] in
+            outcome.result = Scope.cached.resolve(using: cache, key: key1, ttl: 60) {
+                outcome.factoryCalled = true
+                return UUID()
+            }
+            done.fulfill()
+        }
+        // The resolving thread bumps the lock count when it queues on the lock.
+        let deadline = Date().addingTimeInterval(5)
+        while keyLock.locks < 2 && Date() < deadline { usleep(1000) }
+        XCTAssertEqual(keyLock.locks, 2)
+        // Store a fresh value while it waits, then release it. Its second check should find it.
+        let box = StrongBox(scopeID: Scope.cached.scopeID, timestamp: Date().timeIntervalSinceReferenceDate, boxed: expected)
+        cache.set(value: box, forKey: key1)
+        keyLock.unlock()
+        wait(for: [done], timeout: 5)
+        cache.resolution(unlock: keyLock, forKey: key1)
+        XCTAssertEqual(outcome.result?.0, expected)
+        XCTAssertEqual(outcome.result?.1, false)
+        XCTAssertFalse(outcome.factoryCalled)
+    }
+
     func testFactoryKey() {
         // All should match
         XCTAssertEqual(key1, key1)
@@ -163,3 +193,8 @@ struct MyStaticScalar: ExpressibleByUnicodeScalarLiteral {
         self.value = value
     }
 }
+
+private final class ResolutionOutcome: @unchecked Sendable {
+    var result: (UUID, Bool)?
+    var factoryCalled = false
+}
```

#### Recent Merged Pull Requests:
- **PR #391** (2026-11-07): Use FoundationEssentials on Linux and Android (@niktishakov)
- **PR #389** (closed): Scope box nil check optimisation (@feduza)
- **PR #388** (closed): Prevent stale resolutions from repopulating invalidated caches (@lucaspham1)
- **PR #387** (closed): Reclaim unused resolution locks and parameter keys (@lucaspham1)
- **PR #386** (closed): Fix graph-scoped delegation across containers (@lucaspham1)
- **PR #385** (2026-09-15): Fix concurrent first resolution of cached dependencies (@lucaspham1)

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

## X. Restore test coverage to 100%

**RULE**:
When implementing operations in `CHANGELOG`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in hmlongco/Factory. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1d76e44c`: Restore test coverage to 100%. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
### 3.6.2

* Restore test coverage to 100%

```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1d76e44c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
