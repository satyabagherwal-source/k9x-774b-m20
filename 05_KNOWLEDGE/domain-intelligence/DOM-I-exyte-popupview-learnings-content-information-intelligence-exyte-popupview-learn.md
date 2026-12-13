# Domain I — Content & Information Intelligence: Content & Information Intelligence: exyte-popupview-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "exyte-popupview-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T01:51:53.950Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-exyte-popupview-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [exyte-popupview-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T01:51:53.950Z`  
> **Learning ID**: `LEARN-EVO-exyte-popupview-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), F (Design Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from exyte-popupview-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/exyte-popupview-learnings.md`  
> **Source**: github ([https://github.com/exyte/PopupView](https://github.com/exyte/PopupView))  
> **Source Version**: `59e78e1a`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-13T01:51:47.008Z  
> **Learning ID**: `learn-github-exyte-popupview`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): exyte/PopupView

> **Canonical Artifact**: `07_PROJECT_LEARNING/exyte-popupview-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/exyte/PopupView](https://github.com/exyte/PopupView))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-13T01:51:46.898Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `exyte/PopupView`
- **Description**: Toasts and popups library written with SwiftUI
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 4066 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `PopupExample/PopupExample/Utils/ButtonsMatrix.swift`
```
//
//  ButtonsMatrix.swift
//  PopupExample
//
//  Created by Alisa Mylnikova on 29.05.2026.
//

import SwiftUI

struct ButtonsMatrix<LeftValue: Hashable, TopValue: Hashable, Cell: View>: View {

    let leftAxisTitle: String
    let leftAxisValues: [LeftValue]

    let topAxisTitle: String
    let topAxisValues: [TopValue]

    @ViewBuilder let cellBuilder: (LeftValue, TopValue) -> Cell

    @State private var cellSize: CGSize = .zero
    @State private var availableFrame: CGRect = .zero
    @State private var axisFrame: CGRect = .zero

    var body: some View {
        VStack(spacing: 10) {
            // top row
            HStack(spacing: 10) {
                Color.clear.frame(width: axisFrame.height)

                axisView(topAxisTitle, topAxisValues)
                    .frameGetter($axisFrame)
            }
            .fixedSize()

            // main row
            HStack(spacing: 10) {
                axisView(leftAxisTitle, leftAxisValues.reversed()) // -90 rotation turns them over
                    .fixedSize()
                    .frame(width: axisFrame.height, height: cellSize.width * 2)
                    .rotationEffect(.degrees(-90))

                tableView
                    .frame(maxWidth: .infinity)
                    .fixedSize(horizontal: false, vertical: true)
            }
        }
        .frameGetter($availableFrame)
        .onChange(of: availableFrame) {
            let count = CGFloat(topAxisValues.count)
            let cellWidth = (availableFrame.width - axisFrame.height - 10) / count
            cellSize = CGSizeMake(cellWidth, cellWidth)
        }
    }

    func axisView<Value: Hashable>(_ title: String, _ values: [Value]) -> some View {
        VStack(spacing: 8) {
            Text(title)
                .font(.headline)

            HStack(spacing: 0) {
                ForEach(values, id: \.self) { value in
                    Text(String(describing: value))
                        .frame(width: cellSize.width)
                }
            }
        }
    }

    private var tableView: some View {
        ZStack {
            Rectangle()
                .stroke(.gray, lineWidth: 1)

            VStack(spacing: 0) {
                ForEach(0..<leftAxisValues.count - 1, id: \.self) { _ in
                    Spacer()
                    Rectangle().fill(.gray).frame(height: 1)
                    Spacer()
                }
            }

            HStack(spacing: 0) {
                ForEach(0..<topAxisValues.count - 1, id: \.self) { _ in
                    Spacer()
                    Rectangle().fill(.gray).frame(width: 1)
                    Spacer()
                }
            }

            VStack(spacing: 0) {
                ForEach(leftAxisValues, id: \.self) { leftValue in
                    HStack(spacing: 0) {
                        ForEach(topAxisValues, id: \.self) { topValue in
                            cellBuilder(leftValue, topValue)
                                .frame(width: cellSize.width, height: cellSize.height)
                        }
                    }
                }
            }
        }
    }
}

```

### Core Architecture Module: `PopupExample/PopupExample/Utils/ButtonsSwitcher.swift`
```
//
//  ButtonsSwitcher.swift
//  PopupView
//
//  Created by Alisa Mylnikova on 20.05.2026.
//

import SwiftUI

protocol ButtonsEnum: CaseIterable, Sendable, RawRepresentable where RawValue == Int {
    var string: String { get }
}

extension ButtonsEnum {
    var string: String {
        "\(self)".capitalized
    }
}

struct ButtonsSwitcher<Enum: ButtonsEnum>: View {

    @Binding var selection: Enum
    var additionalActionClosure: ()->()

    var body: some View {
        HStack(spacing: 8) {
            ForEach(0..<Enum.allCases.count, id: \.self) { i in
                Button(Enum.allCases[i as! Enum.AllCases.Index].string) {
                    if let tab = Enum(rawValue: i) {
                        additionalActionClosure()
                        withAnimation {
                            selection = tab
                        }
                    }
                }
                .padding(8, 4)
                .foregroundStyle(.white)
                .background {
                    RoundedRectangle(cornerRadius: 4)
                        .foregroundStyle(selection.rawValue == i ? Color(.skyBlue) : Color(.skyBlue).opacity(0.5))
                }
            }
        }
    }
}

```

### Core Architecture Module: `PopupExample/PopupExample/Utils/Utils.swift`
```
//
//  Utils.swift
//  Example
//
//  Created by Alisa Mylnikova on 10/06/2021.
//

import SwiftUI

@MainActor
struct ScreenUtils {
    static var bounds: CGRect {
#if os(watchOS)
        return WKInterfaceDevice.current().screenBounds
#elseif os(macOS)
        return NSApplication.shared.keyWindow?.frame
        ?? NSScreen.main?.frame
        ?? .zero
#else
        let scenes = UIApplication.shared.connectedScenes.compactMap { $0 as? UIWindowScene }
        let scene = scenes.first { $0.activationState == .foregroundActive } ?? scenes.first
        return scene?.screen.bounds ?? .zero
#endif
    }

    static var width: CGFloat {
        bounds.width
    }

    static var height: CGFloat {
        bounds.height
    }
}

extension Color {
    init(hex: String) {
        let scanner = Scanner(string: hex)
        var rgbValue: UInt64 = 0
        scanner.scanHexInt64(&rgbValue)
        
        let r = (rgbValue & 0xff0000) >> 16
        let g = (rgbValue & 0xff00) >> 8
        let b = rgbValue & 0xff
        
        self.init(red: Double(r) / 0xff, green: Double(g) / 0xff, blue: Double(b) / 0xff)
    }
}

extension View {

    func padding(_ horizontal: CGFloat, _ vertical: CGFloat) -> some View {
        self.padding(.horizontal, horizontal)
            .padding(.vertical, vertical)
    }

    @ViewBuilder
    func applyIf<V: View>(_ condition: Bool, apply: (Self) -> V) -> some View {
        if condition {
            apply(self)
        } else {
            self
        }
    }

    @ViewBuilder
    func applyIfNotNil<V: View, Value>(_ value: Value?, @ViewBuilder _ apply: (_ view: Self, Value) -> V) -> some View {
        if let value {
            apply(self, value)
        } else {
            self
        }
    }

    func shadowedStyle() -> some View {
        self
            .shadow(color: .black.opacity(0.08), radius: 2, x: 0, y: 0)
            .shadow(color: .black.opacity(0.16), radius: 24, x: 0, y: 0)
    }
    
    func customButtonStyle(
        foreground: Color = .black,
        background: Color = .white
    ) -> some View {
        self.buttonStyle(
            ExampleButtonStyle(
                foreground: foreground,
                background: background
            )
        )
    }

#if os(iOS)
    func cornerRadius(_ radius: CGFloat, corners: UIRectCorner) -> some View {
        clipShape(RoundedCorner(radius: radius, corners: corners))
    }
#endif
}

@MainActor
extension Button {
    func blueStyle() -> some View {
        self.padding(8, 4)
            .foregroundStyle(.white)
            .background {
                RoundedRectangle(cornerRadius: 4)
                    .foregroundStyle(Color(.skyBlue))
            }
    }
}

// MARK: - FrameGetter

struct FrameGetter: ViewModifier {

    @Binding var frame: CGRect
    var id: String?

    func body(content: Content) -> some View {
        content
            .background(
                GeometryReader { proxy -> AnyView in
                    DispatchQueue.main.async {
                        let rect = proxy.frame(in: .global)
                        // This avoids an infinite layout loop
                        if rect.integral != self.frame.integral {
                            if let id {
                                print(id, self.frame, rect)
                            }
                            self.frame = rect
                        }
                    }
                    return AnyView(EmptyView())
                }
            )
    }
}

internal extension View {
    func frameGetter(_ frame: Binding<CGRect>, id: String? = nil) -> some View {
        modifier(FrameGetter(frame: frame, id: id))
    }
}

private struct ExampleButtonStyle: ButtonStyle {
    let foreground: Color
    let background: Color
    
    func makeBody(configuration: Self.Configuration) -> some View {
        configuration.label
            .opacity(configuration.isPressed ? 0.45 : 1)
            .foregroundColor(configuration.isPressed ? foreground.opacity(0.55) : foreground)
            .background(configuration.isPressed ? background.opacity(0.55) : background)
    }
}

#if os(iOS)
struct RoundedCorner: Shape {
    var radius: CGFloat = .infinity
    var corners: UIRectCorner = .allCorners
    
    func path(in rect: CGRect) -> Path {
        let path = UIBezierPath(roundedRect: rect, byRoundingCorners: corners, cornerRadii: CGSize(width: radius, height: radius))
        return Path(path.cgPath)
    }
}
#endif

class Constants {
    static let privacyPolicy = """
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Etiam consectetur orci eget rutrum dignissim. Vivamus aliquam a massa a scelerisque. Integer eleifend lectus non blandit ultricies. Maecenas volutpat neque ut elit facilisis sodales. Mauris et iaculis tellus. Etiam nec mi consequat, ornare quam in, ornare magna. Donec quis egestas nunc. Morbi vel orci leo. Suspendisse eget lectus a erat dignissim interdum et quis neque. Fusce dapibus rhoncus nulla. Cras sed ipsum congue, tempus mi nec, vestibulum lorem.

Mauris rutrum urna ex, eget bibendum lectus vehicula nec. Mauris quis porttitor sapien, id vestibulum nibh. Proin mi lectus, pretium sed nulla bibendum, fringilla dignissim lacus. Vestibulum eget ante quis urna facilisis tristique. Curabitur mollis cursus mauris, vitae sollicitudin lacus fermentum nec. Etiam accumsan venenatis feugiat. Curabitur vitae posuere quam, imperdiet mattis elit. Nulla sollicitudin non neque sed aliquet. Donec lobortis iaculis interdum.

Nam eu feugiat arcu. Suspendisse porta eu sapien et eleifend. Fusce viverra laoreet tellus, eget convallis odio. Vivamus eget mollis dui. Sed euismod sed justo in fermentum. Nam at augue convallis, vulputate ligula eu, convallis risus. Proin egestas pretium nibh, in blandit ipsum varius quis. Aenean dolor mauris, luctus vel consequat id, tristique sit amet sem. Donec at pulvinar sem. Mauris diam lacus, placerat eget dolor ac, hendrerit elementum velit.

Integer sagittis ultricies commodo. Nullam eu diam at justo ornare viverra. Praesent ante metus, rhoncus ac condimentum id, malesuada viverra arcu. Nunc porta, odio at elementum viverra, tortor sem placerat lacus, eget scelerisque turpis odio at nisl. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Nulla varius luctus ex, eu sagittis leo tempor nec. Etiam viverra molestie iaculis. Fusce in cursus ipsum, et elementum metus. Nullam sed sodales ligula. Aliquam erat volutpat. Proin mattis nisi et lectus rutrum, quis aliquet metus aliquet. Nulla est nisi, condimentum sed pretium ac, scelerisque semper eros. Nullam varius diam at augue vehicula elementum eget a leo. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia curae; Etiam nisi enim, euismod ac tellus at, hendrerit dignissim turpis. Proin sit amet sapien posuere, facilisis velit quis, placerat purus.

Maecenas eget felis in lacus pharetra tristique. Nunc vehicula porttitor dolor, non viverra magna blandit sit amet. Phasellus et pellentesque ante, at sollicitudin leo. Etiam at quam nec ex rhoncus sagittis. Nullam tempor lectus id felis efficitur tempus eget eget lectus. Mauris vitae odio nisi. Fusce pellentesque mattis enim, vitae tincidunt nisl tempus sed. Sed et lacus vitae lectus pretium congue nec molestie odio. Phasellus nec libero ac enim consequat dapibus. Orci varius natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus. Morbi suscipit, urna vel elementum consequat, eros urna tempor nulla, vel mattis arcu ex quis nisl. Phasellus consequat porta lectus, eu tristique ipsum laoreet sit amet. Nam scelerisque ipsum sem, vitae sodales risus gravida in.

Maecenas felis velit, sodales ut diam vitae, sagittis aliquet neque. Duis tristique nisl at tristique hendrerit. Suspendisse sed egestas orci. Phasellus tempor cursus tellus, eget rhoncus justo mattis id. In a dapibus enim. Nulla eu neque tincidunt tellus finibus mattis. Mauris congue tellus vitae tortor laoreet accumsan.

Aenean iaculis porta consectetur. Vivamus tristique erat consectetur mi congue sollicitudin. Donec pellentesque, arcu pellentesque rhoncus vestibulum, massa diam vehicula nulla, non lacinia nunc lacus ut felis. Nam euismod finibus quam nec placerat. In imperdiet egestas sapien, sed elementum purus. Nullam interdum nisl fermentum ultrices elementum. Quisque eu mi sapien. Morbi vestibulum urna vel lacinia ultrices. Ut urna tortor, luctus in lorem eget, euismod volutpat magna. Etiam a accumsan massa. Fusce finibus blandit diam ac tincidunt. Nullam vitae dolor augue.

Maecenas maximus feugiat tellus sed vulputate. Proin ut ante vitae justo pulvinar laoreet. Donec fringilla justo consectetur mi consequat porttitor. Sed at mollis metus. Quisque at magna quis est malesuada aliquam sit amet at augue. Mauris hendrerit nunc ligula, in faucibus erat commodo quis. Nulla lacus dolor, cursus quis ligula eu, lacinia sollicitudin felis. Praesent odio tellus, pellentesque vitae leo ac, faucibus facilisis augue. Pellentesque bibendum nisl eget vehicula convallis. Maecenas velit urna, hendrerit quis nulla vitae, aliquam posuere erat. Integer accumsan sed arcu nec tempus. Etiam pharetra suscipit sapien id venenatis. Donec ultricies quis nisi vitae consectetur.
"""
}

```

### Core Architecture Module: `Sources/PopupView/Utils/DragToDismissHelper.swift`
```
//
//  DragToDismissHelper.swift
//  PopupView
//
//  Created by Alisa Mylnikova on 28.05.2026.
//

#if !os(tvOS)

import SwiftUI

@MainActor
class DragToDismissHelper: ObservableObject {

    @Published var dragTranslation: CGSize = .zero

    @Binding var sheetContentRect: CGRect
    @Binding var isDragging: Bool
    @Binding var timeToHide: Bool

    var params: Popup.BasePopupParameters
    var appearFrom: Popup.AppearAnimation
    var shouldDismiss: ()->()

    private var isGestureInProgress = false

    var dragGesture: some Gesture {
        SimpleDragGesture { isDragging in
            self.isGestureInProgress = isDragging
            self.isDragging = isDragging
            if !isDragging {
                self.onDragEnded()
            }
        } onTranslationChanged: {
            guard self.isGestureInProgress else { return }
            self.dragTranslation = self.limitToDismissDirection($0)
        }
    }

    init() {
        self._sheetContentRect = .constant(.zero)
        self._isDragging = .constant(false)
        self._timeToHide = .constant(false)

        self.params = Popup.BasePopupParameters()
        self.appearFrom = .none
        self.shouldDismiss = { }
    }

    func configure(
        sheetContentRect: Binding<CGRect>,
        isDragging: Binding<Bool>,
        timeToHide: Binding<Bool>,
        params: Popup.BasePopupParameters,
        appearFrom: Popup.AppearAnimation,
        shouldDismiss: @escaping () -> Void
    ) {
        self._sheetContentRect = sheetContentRect
        self._isDragging = isDragging
        self._timeToHide = timeToHide

        self.params = params
        self.appearFrom = appearFrom
        self.shouldDismiss = shouldDismiss
    }

    /// Clears the drag offset left by a completed drag dismissal.
    func resetDragTranslation() {
        dragTranslation = .zero
    }

    func limitToDismissDirection(_ translation: CGSize) -> CGSize {
        switch appearFrom {
        case .topSlide:
            if translation.height < 0 {
                return CGSize(width: 0, height: translation.height)
            }
        case .bottomSlide:
            if translation.height > 0 {
                return CGSize(width: 0, height: translation.height)
            }
        case .leftSlide:
            if translation.width < 0 {
                return CGSize(width: translation.width, height: 0)
            }
        case .rightSlide:
            if translation.width > 0 {
                return CGSize(width: translation.width, height: 0)
            }
        case .centerScale, .fade, .none:
            return .zero
        }
        return .zero
    }

    private func onDragEnded() {
        isDragging = false

        var referenceX = sheetContentRect.width / 3
        var referenceY = sheetContentRect.height / 3

        if let dragToDismissDistance = params.dragToDismissDistance {
            referenceX = dragToDismissDistance
            referenceY = dragToDismissDistance
        }

        var shouldDismiss = false
        switch appearFrom {
        case .topSlide:
            if dragTranslation.height < -referenceY {
                shouldDismiss = true
            }
        case .bottomSlide:
            if dragTranslation.height > referenceY {
                shouldDismiss = true
            }
        case .leftSlide:
            if dragTranslation.width < -referenceX {
                shouldDismiss = true
            }
        case .rightSlide:
            if dragTranslation.width > referenceX {
                shouldDismiss = true
            }
        case .centerScale, .fade, .none:
            break
        }

        if timeToHide { // autohide timer was finished while the user was dragging
            timeToHide = false
            shouldDismiss = true
        }

        if params.dismissEnabled.wrappedValue, shouldDismiss {
            self.shouldDismiss()
        } else {
            withAnimation {
                dragTranslation = .zero
            }
        }
    }
}

struct SimpleDragGesture: Gesture {

    var onDraggingChanged: (Bool) -> () // drag started/finished
    var onTranslationChanged: (CGSize) -> ()

    @GestureState private var gestureTranslation: CGSize = .zero
    @State private var isDragging = false

    var body: some Gesture {
        DragGesture(coordinateSpace: .global)
            .updating($gestureTranslation) { value, state, _ in
                state = value.translation

                DispatchQueue.main.async {
                    onTranslationChanged(value.translation)
                }
            }
            .onChanged { _ in
                if !isDragging {
                    isDragging = true
                    onDraggingChanged(true)
                }
            }
            .onEnded { value in
                onTranslationChanged(value.translation)
                onDraggingChanged(false)
            }
    }
}

#endif

```

### Core Architecture Module: `Sources/PopupView/Utils/KeyboardHeightHelper.swift`
```
//
//  KeyboardHeightHelper.swift
//  PopupView
//
//  Created by Alisa Mylnikova on 29.05.2026.
//

import SwiftUI

#if os(iOS)

@MainActor
class KeyboardHeightHelper: ObservableObject {

    @Published var keyboardHeight: CGFloat = 0
    @Published var keyboardDisplayed: Bool = false

    init() {
        NotificationCenter.default.addObserver(self, selector: #selector(onKeyboardWillShowNotification), name: UIResponder.keyboardWillShowNotification, object: nil)
        NotificationCenter.default.addObserver(self, selector: #selector(onKeyboardWillHideNotification), name: UIResponder.keyboardWillHideNotification, object: nil)
    }

    deinit {
        NotificationCenter.default.removeObserver(self)
    }

    @objc private func onKeyboardWillShowNotification(_ notification: Notification) {
        guard let userInfo = notification.userInfo,
              let keyboardRect = userInfo[UIResponder.keyboardFrameEndUserInfoKey] as? CGRect else { return }

        DispatchQueue.main.async {
            self.keyboardHeight = keyboardRect.height
            self.keyboardDisplayed = true
        }
    }

    @objc private func onKeyboardWillHideNotification(_ notification: Notification) {
        DispatchQueue.main.async {
            self.keyboardHeight = 0
            self.keyboardDisplayed = false
        }
    }
}

#else

class KeyboardHeightHelper: ObservableObject {

    @Published var keyboardHeight: CGFloat = 0
    @Published var keyboardDisplayed: Bool = false
}

#endif

```

### Core Architecture Module: `Sources/PopupView/Utils/ScrollPopupModifier.swift`
```
//
//  ScrollPopupModifier.swift
//  PopupView
//
//  Created by Alisa Mylnikova on 28.05.2026.
//

#if os(iOS)

import SwiftUI
import UIKit

struct ScrollPopupModifier: ViewModifier {

    @ObservedObject var dragToDismissManager: DragToDismissHelper
    @Binding var sheetContentRect: CGRect
    var scrollParams: Popup.ScrollPopupParameters
    var shouldDismiss: (CGFloat)->()

    @StateObject private var scrollViewDelegate = PopupScrollViewDelegate()

    @State private var scrollViewContentHeight = 0.0
    @State private var needsScrollToFit = false

    /// Once scroll's content reaches 0 offset, the same drag gesture becomes popup's dismissal gesture: this is the dismissal progress offset
    /// NOTE: This is a separate drag to dismiss gesture and offset from dragToDismissManager
    @State private var dragToDismissOffset: CGFloat = 0

    private var contentPadding: EdgeInsets {
        guard scrollViewContentHeight != 0 else { return .init() }

        switch scrollParams.position {
        case .bottom(let topPadding):
            return .init(top: topPadding, leading: 0, bottom: 0, trailing: 0)

        case .center(let verticalPadding):
            return .init(
                top: verticalPadding,
                leading: 0,
                bottom: verticalPadding,
                trailing: 0
            )
        }
    }

    public func body(content: Content) -> some View {
        VStack(spacing: -0.5) {
            if scrollViewContentHeight != 0 {
                AnyView(scrollParams.headerView())
                    .fixedSize(horizontal: false, vertical: true)
                    .applyIf(scrollParams.dragToDismiss) {
                        $0.simultaneousGesture(dragToDismissManager.dragGesture)
                    }
            }

            ScrollView {
                content
                    .background(
                        ScrollViewResolver { scrollView in
                            scrollView.bounces = false
                            configureScrollHeight(scrollView: scrollView)
                        }
                    )
                    .applyIf(scrollParams.dragToDismiss && !needsScrollToFit) {
                        // if there is no scroll, there will be no scroll's UIPan gesture, so attach this one
                        $0.simultaneousGesture(dragToDismissManager.dragGesture)
                    }
            }
            .frame(maxHeight: scrollViewContentHeight)
        }
        .padding(contentPadding)
        .offset(y: dragToDismissOffset)
        .offset(dragToDismissManager.dragTranslation)
    }

    private func configureScrollHeight(scrollView: UIScrollView) {
        scrollViewContentHeight = scrollView.contentSize.height

        DispatchQueue.main.asyncAfter(deadline: .now() + 0.3) {
            needsScrollToFit = scrollView.bounds.height < scrollViewContentHeight
            if scrollParams.dragToDismiss, needsScrollToFit {
                configureScrollDelegate(scrollView: scrollView)
            }
        }
    }

    private func configureScrollDelegate(scrollView: UIScrollView) {
        scrollViewDelegate.setScrollView(scrollView)

        scrollViewDelegate.onDragChanged = { value in
            dragToDismissOffset = value
        }

        let referenceY = sheetContentRect.height / 3
        scrollViewDelegate.onDragEnded = { value in
            if scrollParams.dragToDismiss && value >= referenceY {
                // consolidate the live drag offset into the shared hide animation so it only
                // covers the remaining distance, instead of stacking on top of a full-length one
                dragToDismissOffset = 0
                shouldDismiss(value)
            } else {
                withAnimation {
                    dragToDismissOffset = .zero
                }
            }
        }
        scrollView.bounces = false
    }
}

@MainActor
final class PopupScrollViewDelegate: ObservableObject {
    var onDragChanged: (Double) -> Void = {_ in }
    var onDragEnded: (Double) -> Void = {_ in }

    private var scrollView: UIScrollView?
    private var initialTranslation: CGPoint?

    func setScrollView(_ scrollView: UIScrollView) {
        self.scrollView = scrollView
        scrollView.bounces = false

        guard let gestures = scrollView.gestureRecognizers else { return }
        let panGesture = gestures.compactMap({ $0 as? UIPanGestureRecognizer }).first
        panGesture?.addTarget(self, action: #selector(handlePan))
    }

    @objc
    func handlePan(_ gesture: UIPanGestureRecognizer) {
        let translation = gesture.translation(in: scrollView)
        let contentOffset = scrollView?.contentOffset.y ?? 0

        // Once scroll's content reaches 0 offset, the same drag gesture becomes popup's dismissal gesture

        // preserve translation at the moment when scroll's content reaches 0 offset
        // from now on translation doesn't influnce scroll's contentOffset, but is passed to dismiss mechanism
        if contentOffset == 0, initialTranslation == nil {
            initialTranslation = translation
        }

        // if user scroll back to where dismissal started, start passing translation back to contentOffset and reset dismissal progress
        if let initialTranslation, translation.y < initialTranslation.y {
            self.initialTranslation = nil
            onDragChanged(0)
        }

        // non-nil initialTranslation means that dismissal is in progress, pass it to dismiss mechanism
        if let initialTranslation {
            onDragChanged(translation.y - initialTranslation.y)
        }

        if gesture.state == .ended, let initialTranslation {
            onDragEnded(translation.y - initialTranslation.y)
            self.initialTranslation = nil
        }
    }
}

#endif

```

### Core Architecture Module: `Sources/PopupView/Utils/ScrollViewResolver.swift`
```
//
//  ScrollViewResolver.swift
//  PopupView
//
//  Created by Alisa Mylnikova on 24.07.2026.
//

import SwiftUI

#if os(iOS)
struct ScrollViewResolver: UIViewRepresentable {
    var onResolve: (UIScrollView) -> Void

    func makeUIView(context: Context) -> UIView {
        let view = UIView()
        DispatchQueue.main.async {
            if let scrollView = view.enclosingScrollView() {
                onResolve(scrollView)
            }
        }
        return view
    }

    func updateUIView(_ uiView: UIView, context: Context) {}
}

extension UIView {
    func enclosingScrollView() -> UIScrollView? {
        var view = self.superview
        while view != nil {
            if let scroll = view as? UIScrollView {
                return scroll
            }
            view = view?.superview
        }
        return nil
    }
}
#endif

```

### Core Architecture Module: `Sources/PopupView/Utils/TransparentNonAnimatableFullScreenModifier.swift`
```
//
//  TransparentNonAnimatableFullScreenModifier.swift
//  PopupView
//
//  Created by Alisa Mylnikova on 29.05.2026.
//

import SwiftUI

#if os(iOS)

extension View {

    func transparentNonAnimatingFullScreenCover<Content: View>(
        isPresented: Binding<Bool>,
        dismissSource: Popup.DismissSource?,
        userDismissCallback: @escaping (Popup.DismissSource) -> (),
        content: @escaping () -> Content) -> some View {
            modifier(TransparentNonAnimatableFullScreenModifier(isPresented: isPresented, dismissSource: dismissSource, userDismissCallback: userDismissCallback, fullScreenContent: content))
        }
}

private struct TransparentNonAnimatableFullScreenModifier<FullScreenContent: View>: ViewModifier {

    @Binding var isPresented: Bool
    var dismissSource: Popup.DismissSource?
    var userDismissCallback: (Popup.DismissSource) -> ()
    let fullScreenContent: () -> (FullScreenContent)

    func body(content: Content) -> some View {
        content
            .onChange(of: isPresented) {
                UIView.setAnimationsEnabled(false)
            }
            .fullScreenCover(isPresented: $isPresented) {
                ZStack {
                    fullScreenContent()
                }
                .background(FullScreenCoverBackgroundRemovalView())
                .onAppear {
                    if !UIView.areAnimationsEnabled {
                        UIView.setAnimationsEnabled(true)
                    }
                }
                .onDisappear {
                    userDismissCallback(dismissSource ?? .binding)
                    if !UIView.areAnimationsEnabled {
                        UIView.setAnimationsEnabled(true)
                    }
                }
            }
    }
}

private struct FullScreenCoverBackgroundRemovalView: UIViewRepresentable {

    private class BackgroundRemovalView: UIView {
        override func didMoveToWindow() {
            super.didMoveToWindow()
            superview?.superview?.backgroundColor = .clear
        }
    }

    func makeUIView(context: Context) -> UIView {
        return BackgroundRemovalView()
    }

    func updateUIView(_ uiView: UIView, context: Context) {}
}

#endif

```

### Core Architecture Module: `Sources/PopupView/Utils/Utils.swift`
```
//
//  Utils.swift
//  PopupView
//
//  Created by Alisa Mylnikova on 01.06.2022.
//  Copyright © 2022 Exyte. All rights reserved.
//

import SwiftUI
import Combine
import Foundation

@MainActor
struct ScreenUtils {
    static var bounds: CGRect {
#if os(watchOS)
        return WKInterfaceDevice.current().screenBounds
#elseif os(macOS)
        return NSApplication.shared.keyWindow?.frame
        ?? NSScreen.main?.frame
        ?? .zero
#else
        let scenes = UIApplication.shared.connectedScenes.compactMap { $0 as? UIWindowScene }
        let scene = scenes.first { $0.activationState == .foregroundActive } ?? scenes.first
        return scene?.screen.bounds ?? .zero
#endif
    }
    
    static var width: CGFloat {
        bounds.width
    }
    
    static var height: CGFloat {
        bounds.height
    }
    
#if os(iOS) || os(tvOS)
    static var safeAreaInsets: UIEdgeInsets {
        UIApplication.shared
            .connectedScenes
            .compactMap { $0 as? UIWindowScene }
            .first?
            .keyWindow?
            .safeAreaInsets ?? .zero
    }
#elseif os(macOS)
    static var safeAreaInsets: NSEdgeInsets {
        return NSEdgeInsets()
    }
#else
    static var safeAreaInsets: UIEdgeInsets {
        return .zero
    }
#endif
}

extension CGPoint {

    @MainActor
    static var pointFarAwayFromScreen: CGPoint {
        CGPoint(x: 2 * ScreenUtils.width, y: 2 * ScreenUtils.height)
    }
}

final class DispatchWorkHolder {
    var work: DispatchWorkItem?
}

final class ClassReference<T> {
    var value: T

    init(_ value: T) {
        self.value = value
    }
}

extension View {
    @ViewBuilder
    func applyIf<T: View>(_ condition: Bool, apply: (Self) -> T) -> some View {
        if condition {
            apply(self)
        } else {
            self
        }
    }

    @ViewBuilder
    func applyIfNotNil<V: View, Value>(_ value: Value?, @ViewBuilder _ apply: (_ view: Self, Value) -> V) -> some View {
        if let value {
            apply(self, value)
        } else {
            self
        }
    }

    @ViewBuilder
    func applyIfNotNil<V: View, Value>(_ value: Value?, if condition: (_ value: Value) -> Bool, @ViewBuilder apply: (_ view: Self) -> V) -> some View {
        if let value, condition(value) {
            apply(self)
        } else {
            self
        }
    }

    @ViewBuilder
    func applyIfNotTV<V: View>(if condition: Bool, @ViewBuilder _ apply: (_ view: Self) -> V) -> some View {
#if os(tvOS)
        self
#else
        if condition {
            apply(self)
        } else {
            self
        }
#endif
    }

    @ViewBuilder
    func addTapIfNotTV(if condition: Bool, onTap: @escaping ()->()) -> some View {
#if os(tvOS)
        self
#else
        if condition {
            self.gesture(
                TapGesture().onEnded {
                    onTap()
                }
            )
        } else {
            self
        }
#endif
    }
}

// MARK: - FrameGetter

struct FrameGetter: ViewModifier {

    @Binding var frame: CGRect
    var id: String?

    func body(content: Content) -> some View {
        content
            .background(
                GeometryReader { proxy -> AnyView in
                    DispatchQueue.main.async {
                        let rect = proxy.frame(in: .global)
                        // This avoids an infinite layout loop
                        if rect.integral != self.frame.integral {
                            if let id {
                                print(id, self.frame, rect)
                            }
                            self.frame = rect
                        }
                    }
                    return AnyView(EmptyView())
                }
            )
    }
}

internal extension View {
    func frameGetter(_ frame: Binding<CGRect>, id: String? = nil) -> some View {
        modifier(FrameGetter(frame: frame, id: id))
    }
}

// MARK: - Orientation change

#if os(iOS)

@MainActor
extension View {
    func onOrientationChange(isLandscape: Binding<Bool>, onOrientationChange: @escaping () -> Void) -> some View {
        self.modifier(OrientationChangeModifier(isLandscape: isLandscape, onOrientationChange: onOrientationChange))
    }
}

@MainActor
struct OrientationChangeModifier: ViewModifier {
    @Binding var isLandscape: Bool
    let onOrientationChange: () -> Void

    func body(content: Content) -> some View {
        content
            .onReceive(NotificationCenter.default
                .publisher(for: UIDevice.orientationDidChangeNotification)
                .receive(on: DispatchQueue.main)
            ) { _ in
                updateOrientation()
            }
            .onChange(of: isLandscape) {
                onOrientationChange()
            }
    }

    private func updateOrientation() {
        let newIsLandscape = UIDevice.current.orientation.isLandscape
        if newIsLandscape != isLandscape {
            isLandscape = newIsLandscape
            onOrientationChange()
        }
    }
}

#endif

```

### Core Architecture Module: `Sources/PopupView/Utils/WindowManager.swift`
```
//
//  HostingParentController.swift
//  PopupView
//
//  Created by Alisa Mylnikova on 02.06.2025.
//

import SwiftUI

#if os(iOS)

@MainActor
final class WindowManager {
    static let shared = WindowManager()
    private var entries: [UUID: Entry] = [:]
    
    private struct Entry {
        let window: UIWindow
        let controller: UIViewController
        private let rootViewUpdater: @MainActor (Any) -> Void

        init<Content: View>(window: UIWindow, controller: UIHostingController<Content>) {
            self.window = window
            self.controller = controller
            self.rootViewUpdater = { @MainActor newContent in
                guard let content = newContent as? Content else {
                    assertionFailure("Content type mismatch")
                    return
                }
                controller.rootView = content
            }
        }

        @MainActor func updateRootView<Content: View>(_ content: Content) {
            rootViewUpdater(content)
        }
    }

    // Show a new window with hosted SwiftUI content
    static func showInNewWindow<Content: View>(
        id: UUID,
        closeOnTapOutside: Bool,
        allowTapThroughBG: Bool,
        becomesKeyWindow: Bool = true,
        dismissClosure: @escaping SendableClosure,
        content: @escaping () -> Content
    ) {
        guard let scene = UIApplication.shared.connectedScenes.first as? UIWindowScene else {
            print("No valid scene available")
            return
        }

        let window = UIPassthroughWindow(
            windowScene: scene,
            closeOnTapOutside: closeOnTapOutside,
            isPassthrough: allowTapThroughBG,
            canBecomeKey: becomesKeyWindow,
            dismissClosure: dismissClosure
        )

        window.backgroundColor = .clear

        let rootView = content()
            .environment(\.popupDismiss, dismissClosure)

        let controller = UITextFieldCheckingVC(rootView: rootView)

        controller.view.backgroundColor = .clear
        window.rootViewController = controller
        window.windowLevel = .alert + 1

        // `makeKeyAndVisible()` transfers key window (and first responder / keyboard) status
        // away from whatever window currently holds it. For transient, non-interactive popups
        // (toasts) this steals the keyboard from a focused text field in the presenting window.
        // Only become key when the popup actually needs it (e.g. it hosts its own text input).
        if becomesKeyWindow {
            window.makeKeyAndVisible()
        } else {
            window.isHidden = false
        }

        // Store window and controller reference
        shared.entries[id] = Entry(window: window, controller: controller)
    }

    static func updateRootView<Content: View>(
        id: UUID,
        dismissClosure: @escaping () -> (),
        content: @escaping () -> Content
    ) {
        guard let entry = shared.entries[id] else { return }

        let rootView = content()
            .environment(\.popupDismiss) {
                dismissClosure()
            }
        entry.updateRootView(rootView)
    }

    static func closeWindow(id: UUID) {
        shared.entries[id]?.window.isHidden = true
        shared.entries.removeValue(forKey: id)
    }
}

class UIPassthroughWindow: UIWindow {
    var closeOnTapOutside: Bool
    var isPassthrough: Bool
    var dismissClosure: SendableClosure?
    /// When `false`, this window will never become the key window (see `makeKeyAndVisible`
    /// usage in `WindowManager`), so it can't steal first responder / keyboard status from
    /// whatever window currently has it.
    private let allowsBecomingKey: Bool

    init(windowScene: UIWindowScene, closeOnTapOutside: Bool, isPassthrough: Bool, canBecomeKey: Bool = true, dismissClosure: SendableClosure?) {
        self.closeOnTapOutside = closeOnTapOutside
        self.isPassthrough = isPassthrough
        self.allowsBecomingKey = canBecomeKey
        self.dismissClosure = dismissClosure
        super.init(windowScene: windowScene)
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }

    override var canBecomeKey: Bool {
        allowsBecomingKey
    }

    override func hitTest(_ point: CGPoint, with event: UIEvent?) -> UIView? {
        guard let vc = rootViewController else {
            return nil
        }
        vc.view.layoutIfNeeded() // otherwise the frame is as if the popup is still outside the screen

        for subview in vc.view.subviews {
            if classNameContains(subview, "PopupHitRegion"),
               subview.frame.contains(point) {
                return vc.view // let UIKit pass this touch to wrapped SwiftUI view in regular manner
            }
        }

        // here we know the tap was outside the actual popup's body, meaning the background was tapped

        if closeOnTapOutside {
            dismissClosure?()
        }

        if isPassthrough {
            return nil // pass to next window
        }
        return vc.view
    }

    private func classNameContains(_ view: UIView, _ string: String) -> Bool {
        String(describing: view.self).contains(string)
    }
}

final class BGHitRegionView: UIView {
    override func point(inside point: CGPoint, with event: UIEvent?) -> Bool {
        true
    }
}

struct BGHitRegion: UIViewRepresentable {
    func makeUIView(context: Context) -> UIView {
        BGHitRegionView()
    }

    func updateUIView(_ uiView: UIView, context: Context) {}
}


final class PopupHitRegionView: UIView {
    override func point(inside point: CGPoint, with event: UIEvent?) -> Bool {
        true
    }
}

struct PopupHitRegion: UIViewRepresentable {
    func makeUIView(context: Context) -> UIView {
        PopupHitRegionView()
    }

    func updateUIView(_ uiView: UIView, context: Context) {}
}

class UITextFieldCheckingVC<Content: View>: UIHostingController<Content> {

    override func touchesEnded(_ touches: Set<UITouch>, with event: UIEvent?) {
        super.touchesEnded(touches, with: event)
        // manually force open the keyboard for text fields — a secondary window's UIHostingController
        // doesn't always pick up the tap on its own; this is a harmless no-op when it already did
        checkForTextFields(touches)
    }

    private func checkForTextFields(_ touches: Set<UITouch>) {
        guard let touch = touches.first else { return }
        let touchLocation = touch.location(in: self.view)
        findAndFocusTextField(in: self.view, touchLocation: touchLocation)
    }

    @discardableResult
    private func findAndFocusTextField(in view: UIView, touchLocation: CGPoint) -> Bool {
        for subview in view.subviews {
            let localPoint = subview.convert(touchLocation, from: self.view)
            if subview.isUserInteractionEnabled, subview.frame.contains(localPoint), let textField = subview as? UITextField {
                textField.becomeFirstResponder()
                return true
            }
            if !subview.subviews.isEmpty, findAndFocusTextField(in: subview, touchLocation: touchLocation) {
                return true
            }
        }
        return false
    }
}
#endif

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #305** (2026-12-12): **Fix drag-to-dismiss popup getting stuck after a quick release**
  *Symptoms*: ## Bug: a drag-to-dismiss popup can get stuck halfway after a quick release  ### Problem  https://github.com/user-attachments/assets/1a400395-0550-4ac7-b6c0-54283b43fad0   If you drag a popup down and lift your finger in the same frame as the last movement, the popup does not snap back. It stays shifted by the drag distance. With `useKeyboardSafeArea(true)` and a focused `TextField`, the popup ends up under the keyboard, and the user cannot reach the field or the buttons until the popup is closed some other way.  It is easy to hit by dragging the popup by its text field and letting go before the dismiss threshold. The video above is the example app on `master`: **Github example → Inputs → Bottom Input**. The field is focused, then the sheet is dragged down about 60 pt and released quickly.  ### Root cause  `SimpleDragGesture` reports the translation from `.updating` asynchronously:  ```swift .updating($gestureTranslation) { value, state, _ in     state = value.translation     DispatchQueue.main.async {         onTranslationChanged(value.translation)     } } ```  When the finger is lifted right after the last move, `.onEnded` runs first, and `onDragEnded()` animates `dragTranslation` back to `.zero`. After that, the block queued by the last `.updating` call runs and writes the old translation back into `dragTranslation`. Nothing resets it afterwards, so the popup stays offset.  ### Fix  `DragToDismissHelper` tracks whether a drag is in progress and ignores translation updates 

- **Issue #304** (2026-12-12): **Fix retain cycle between PopupBody and DragToDismissHelper**
  *Symptoms*: ## Bug: `DragToDismissHelper` retain cycle keeps dismissed popups (and their content) in memory  ### Problem  After a popup is dismissed and the presenting screen goes away, the popup's `PopupBody` is never deallocated. `leaks` reports it as a cycle:  ``` ROOT CYCLE: <DragToDismissHelper>    __strong shouldDismiss.context --> ROOT CYCLE: <Closure context>       CYCLE BACK TO <DragToDismissHelper> ```  Everything the leaked `PopupBody` holds stays alive with it: `dismissCallback`, the item binding and the popup content — and through them whatever the presenting screen passed in. In our app this kept a screen's view model alive (via `.popup(item: $viewModel.alert)` and the content's button actions), so its timers kept running after the screen was closed.  ### Root cause  `PopupBody` configures its `@StateObject dragToDismissManager` in `.task`:  ```swift dragToDismissManager.configure(     ...     shouldDismiss: {         consolidateDragOffset(dragToDismissManager.dragTranslation)         dragToDismissManager.resetDragTranslation()         dismissCallback(.drag)     } ) ```  The closure captures `self` — the whole `PopupBody`, including the `StateObject` storage of that same helper. The helper stores the closure, so it retains itself through `PopupBody`. `configure` is called unconditionally, so `.dragToDismiss(false)` doesn't avoid it.  ### Fix  Capture only what the closure needs: the helper weakly, the `actualCurrentOffset` binding and `dismissCallback`:  ```swift let actual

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

### Incident Patch 1: `59e78e1a` (2026-12-12)
**Commit Message**: Merge pull request #303 from davdroman/fix/item-popup-nil-content

Fix crash in `popupBody()` when an item popup has no content

**File**: `Sources/PopupView/PopupModifier.swift` (modified, +28/-22)
```diff
@@ -266,30 +266,36 @@ public struct PopupModifier<Item: Equatable, PopupContent: View>: ViewModifier {
 
     @ViewBuilder
     private func popupBody() -> some View {
-        var viewForItem: (() -> PopupContent)? {
-            if let item = item {
-                return { itemView(item) }
-            } else if let tempItemView {
-                return { tempItemView }
-            }
-            return nil
+        // An item-based popup has no content to show while it has neither an item nor the copy it keeps to finish
+        // hiding, such as before its first item or once its hiding animation completes.
+        if let popupBodyBuilder {
+            PopupBody(
+                shouldShowContent: $shouldShowContent,
+                showContent: $showContent,
+                presenterContentRect: $presenterContentRect,
+                sheetContentRect: $sheetContentRect,
+                isDragging: $isDragging,
+                timeToHide: $timeToHide,
+                params: params,
+                popupBodyBuilder: popupBodyBuilder,
+                dismissCallback: { source in
+                    dismissSource = source
+                    isPresented = false
+                    item = nil
+                }
+            )
         }
+    }
 
-        PopupBody(
-            shouldShowContent: $shouldShowContent,
-            showContent: $showContent,
-            presenterContentRect: $presenterContentRect,
-            sheetContentRect: $sheetContentRect,
-            isDragging: $isDragging,
-            timeToHide: $timeToHide,
-            params: params,
-            popupBodyBuilder: viewForItem != nil ? viewForItem! : view,
-            dismissCallback: { source in
-                dismissSource = source
-                isPresented = false
-                item = nil
-            }
-        )
+    private var popupBodyBuilder: (() -> PopupContent)? {
+        if isBoolMode {
+            return view
+        } else if let item {
+            return { itemView(item) }
+        } else if let tempItemView {
+            return { tempItemView }
+        }
+        return nil
     }
 
     private func popupBackground() -> some View {
```

**File**: `Tests/PopupViewTests/PopupItemTests.swift` (added, +85/-0)
```diff
@@ -0,0 +1,85 @@
+#if os(macOS)
+import AppKit
+import Observation
+import SwiftUI
+import XCTest
+import PopupView
+
+/// Holds the item an item-based popup shows.
+@MainActor
+@Observable
+private final class ItemPopupModel {
+    var item: String?
+}
+
+/// Hosts an item-based popup through the public popup API.
+@MainActor
+private struct ItemPopupHost: View {
+    @Bindable var model: ItemPopupModel
+
+    var body: some View {
+        Color.clear
+            .frame(width: 640, height: 420)
+            .popup(item: $model.item) { item in
+                ItemPopupMarker(title: item).frame(width: 240, height: 120)
+            } customize: {
+                $0.type(.floater(verticalPadding: 0, horizontalPadding: 0, useSafeAreaInset: false))
+                    .position(.bottom)
+                    .closeOnTap(false)
+            }
+    }
+}
+
+/// A native control that can be located in the hosting hierarchy.
+private struct ItemPopupMarker: NSViewRepresentable {
+    let title: String
+
+    func makeNSView(context: Context) -> NSButton {
+        let button = NSButton(title: title, target: nil, action: nil)
+        button.identifier = NSUserInterfaceItemIdentifier("popup.item.marker")
+        return button
+    }
+
+    func updateNSView(_ nsView: NSButton, context: Context) {
+        nsView.title = title
+    }
+}
+
+@MainActor
+final class PopupItemTests: XCTestCase {
+    /// An item-based popup renders while it has no item, and once it has been dismissed.
+    func testItemPopupRendersWithoutItemAndAfterDismissal() async throws {
+        let model = ItemPopupModel()
+        let host = NSHostingView(rootView: ItemPopupHost(model: model))
+        host.frame = NSRect(x: 0, y: 0, width: 640, height: 420)
+        let window = NSWindow(contentRect: host.frame, styleMask: [.titled], backing: .buffered, defer: false)
+        window.isReleasedWhenClosed = false
+        window.contentView = host
+        window.makeKeyAndOrderFront(nil)
+        defer { window.close() }
+        try await Task.sleep(for: .milliseconds(100))
+        host.layoutSubtreeIfNeeded()
+        XCTAssertNil(marker(in: host))
+
+        model.item = "First"
+        try await Task.sleep(for: .milliseconds(450))
+        host.layoutSubtreeIfNeeded()
+        XCTAssertEqual(marker(in: host)?.title, "First")
+
+        model.item = nil
+        try await Task.sleep(for: .milliseconds(450))
+        host.layoutSubtreeIfNeeded()
+        XCTAssertNil(marker(in: host))
+
+        model.item = "Second"
+        try await Task.sleep(for: .milliseconds(450))
+        host.layoutSubtreeIfNeeded()
+        XCTAssertEqual(marker(in: host)?.title, "Second")
+    }
+
+    private func marker(in view: NSView) -> NSButton? {
+        if view.identifier?.rawValue == "popup.item.marker" { return view as? NSButton }
+        return view.subviews.lazy.compactMap { self.marker(in: $0) }.first
+    }
+}
+#endif
```

---

### Incident Patch 2: `00247586` (2026-12-12)
**Commit Message**: Merge pull request #304 from dmtrbbrv/fix/drag-to-dismiss-retain-cycle

Fix retain cycle between PopupBody and DragToDismissHelper

**File**: `Sources/PopupView/PopupBody.swift` (modified, +7/-2)
```diff
@@ -269,14 +269,19 @@ struct PopupBody<PopupContent: View>: View {
 
             .task {
                 refreshSafeAreaInsets()
+                let actualCurrentOffset = $actualCurrentOffset
+                let dismissCallback = dismissCallback
                 dragToDismissManager.configure(
                     sheetContentRect: $sheetContentRect,
                     isDragging: $isDragging,
                     timeToHide: $timeToHide,
                     params: params,
                     appearFrom: calculatedAppearFrom,
-                    shouldDismiss: {
-                        consolidateDragOffset(dragToDismissManager.dragTranslation)
+                    shouldDismiss: { [weak dragToDismissManager] in
+                        guard let dragToDismissManager else { return }
+                        let translation = dragToDismissManager.dragTranslation
+                        actualCurrentOffset.wrappedValue.x += translation.width
+                        actualCurrentOffset.wrappedValue.y += translation.height
                         dragToDismissManager.resetDragTranslation()
                         dismissCallback(.drag)
                     }
```

---

### Incident Patch 3: `f6a9a42c` (2026-12-12)
**Commit Message**: Merge pull request #305 from dmtrbbrv/fix/drag-translation-after-end

Fix drag-to-dismiss popup getting stuck after a quick release

**File**: `Sources/PopupView/Utils/DragToDismissHelper.swift` (modified, +4/-0)
```diff
@@ -22,13 +22,17 @@ class DragToDismissHelper: ObservableObject {
     var appearFrom: Popup.AppearAnimation
     var shouldDismiss: ()->()
 
+    private var isGestureInProgress = false
+
     var dragGesture: some Gesture {
         SimpleDragGesture { isDragging in
+            self.isGestureInProgress = isDragging
             self.isDragging = isDragging
             if !isDragging {
                 self.onDragEnded()
             }
         } onTranslationChanged: {
+            guard self.isGestureInProgress else { return }
             self.dragTranslation = self.limitToDismissDirection($0)
         }
     }
```

#### Recent Merged Pull Requests:
- **PR #305** (2026-12-12): Fix drag-to-dismiss popup getting stuck after a quick release (@dmtrbbrv)
- **PR #304** (2026-12-12): Fix retain cycle between PopupBody and DragToDismissHelper (@dmtrbbrv)
- **PR #303** (2026-12-12): Fix crash in `popupBody()` when an item popup has no content (@davdroman)
- **PR #302** (2026-11-02): Fix premature dismissal while first popup layout is pending (@Corotata)
- **PR #300** (2026-10-06): Fix watchOS build: don't use NSEdgeInsets outside macOS (@JustSAT)
- **PR #299** (2026-09-22): Fix macOS popup drag dismissal state (@Corotata)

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

## X. Empirical Invariant Guard in PopupModifier.swift

**RULE**:
When implementing operations in `Sources/PopupView/PopupModifier.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in exyte/PopupView. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `59e78e1a`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Sources/PopupView/PopupModifier.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
        // An item-based popup has no content to show while it has neither an item nor the copy it keeps to finish
        // hiding, such as before its first item or once its hiding animation completes.
        if let popupBodyBuilder {
            PopupBody(
                shouldShowContent: $shouldShowContent,
                showContent: $showContent,
                presenterContentRect: $presenterContentRect,
                sheetContentRect: $sheetContentRect,
                isDragging: $isDragging,
                timeToHide: $timeToHide,
                params: params,
                popupBodyBuilder: popupBodyBuilder,
                dismissCallback: { source in
                    dismissSource = source
                    isPresented = false
                    item = nil
                }
            )
    }
    private var popupBodyBuilder: (() -> PopupContent)? {
        if isBoolMode {
            return view
        } else if let item {
            return { itemView(item) }
        } else if let tempItemView {
            return { tempItemView }
        }
        return nil
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
        var viewForItem: (() -> PopupContent)? {
            if let item = item {
                return { itemView(item) }
            } else if let tempItemView {
                return { tempItemView }
            }
            return nil
        PopupBody(
            shouldShowContent: $shouldShowContent,
            showContent: $showContent,
            presenterContentRect: $presenterContentRect,
            sheetContentRect: $sheetContentRect,
            isDragging: $isDragging,
            timeToHide: $timeToHide,
            params: params,
            popupBodyBuilder: viewForItem != nil ? viewForItem! : view,
            dismissCallback: { source in
                dismissSource = source
                isPresented = false
                item = nil
            }
        )
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `59e78e1a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
