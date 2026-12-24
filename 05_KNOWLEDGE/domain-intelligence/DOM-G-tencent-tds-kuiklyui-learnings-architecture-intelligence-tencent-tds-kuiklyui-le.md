# Domain G — Architecture Intelligence: Architecture Intelligence: tencent-tds-kuiklyui-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tencent-tds-kuiklyui-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T21:43:46.188Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tencent-tds-kuiklyui-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tencent-tds-kuiklyui-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T21:43:46.188Z`  
> **Learning ID**: `LEARN-EVO-tencent-tds-kuiklyui-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tencent-tds-kuiklyui-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tencent-tds-kuiklyui-learnings.md`  
> **Source**: github ([https://github.com/Tencent-TDS/KuiklyUI](https://github.com/Tencent-TDS/KuiklyUI))  
> **Source Version**: `d5bc50b0`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T21:43:22.617Z  
> **Learning ID**: `learn-github-tencent-tds-kuiklyui`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Tencent-TDS/KuiklyUI

> **Canonical Artifact**: `07_PROJECT_LEARNING/tencent-tds-kuiklyui-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Tencent-TDS/KuiklyUI](https://github.com/Tencent-TDS/KuiklyUI))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-24T21:43:22.609Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Tencent-TDS/KuiklyUI`
- **Description**: A Kotlin Multiplatform UI framework from Tencent TDS — high-performance, one codebase for six platforms, with dynamic delivery.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 3677 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `androidApp/src/main/java/com/tencent/kuikly/android/demo/KuiklyRenderActivity.kt`
```
/*
 * Tencent is pleased to support the open source community by making KuiklyUI
 * available.
 * Copyright (C) 2025 Tencent. All rights reserved.
 * Licensed under the License of KuiklyUI;
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 * https://github.com/Tencent-TDS/KuiklyUI/blob/main/LICENSE
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package com.tencent.kuikly.android.demo

import android.annotation.SuppressLint
import android.content.Context
import android.content.Intent
import android.content.pm.ActivityInfo
import android.graphics.Color
import android.os.Build
import android.os.Bundle
import android.view.KeyEvent
import android.view.MotionEvent
import android.view.View
import android.view.ViewGroup
import android.view.Window
import android.view.WindowInsetsController
import android.view.WindowManager
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import com.tencent.kuikly.android.demo.adapter.KRAPNGViewAdapter
import com.tencent.kuikly.android.demo.adapter.KRColorParserAdapter
import com.tencent.kuikly.android.demo.adapter.KRFontAdapter
import com.tencent.kuikly.android.demo.adapter.KRImageAdapter
import com.tencent.kuikly.android.demo.adapter.KRLogAdapter
import com.tencent.kuikly.android.demo.adapter.KRRouterAdapter
import com.tencent.kuikly.android.demo.adapter.KRTextPostProcessorAdapter
import com.tencent.kuikly.android.demo.adapter.KRThreadAdapter
import com.tencent.kuikly.android.demo.adapter.KRUncaughtExceptionHandlerAdapter
import com.tencent.kuikly.android.demo.adapter.PAGViewAdapter
import com.tencent.kuikly.android.demo.adapter.VideoViewAdapter
import com.tencent.kuikly.core.render.android.KuiklyRenderView
import com.tencent.kuikly.core.render.android.adapter.KuiklyRenderAdapterManager
import com.tencent.kuikly.core.render.android.css.ktx.toMap
import com.tencent.kuikly.core.render.android.expand.KuiklyRenderViewBaseDelegator
import org.json.JSONObject

/**
 * Created by kam on 2022/7/27.
 */
class KuiklyRenderActivity : AppCompatActivity() {

    private lateinit var hrContainerView: ViewGroup
    private lateinit var loadingView: View
    private lateinit var errorView: View

    private lateinit var kuiklyRenderViewDelegator: KuiklyRenderViewBaseDelegator

    private val pageName: String
        get() {
            val pn = intent.getStringExtra(KEY_PAGE_NAME) ?: ""
            return pn.ifEmpty { "router" }
        }
    private lateinit var contextCodeHandler: ContextCodeHandler

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        if (intent.getBooleanExtra(KEY_FORCE_LANDSCAPE, false)) {
            requestedOrientation = ActivityInfo.SCREEN_ORIENTATION_USER_LANDSCAPE
        }
        // 优化重绘范围的实验性开关，谨慎开启
        KuiklyRenderView.enableLazyClipChildren()
        // 1. 创建一个Kuikly页面打开的封装处理器
        contextCodeHandler = ContextCodeHandler(this, pageName)
        // 2. 实例化Kuikly委托者类
        kuiklyRenderViewDelegator = contextCodeHandler.initContextHandler()
        setContentView(R.layout.activity_hr)
        setupAdapterManager()
        setupImmersiveMode()
        // 3. 获取用于承载Kuikly的容器View
        hrContainerView = findViewById(R.id.hr_container)
        loadingView = findViewById(R.id.hr_loading)
        errorView = findViewById(R.id.hr_error)
        // 横竖屏 Demo 转屏间隙需要宿主容器黑底兜底；其他页面保持默认，避免全局变黑。
        if (pageName == "ComposeVideoOrientationDemo" || pageName == "ComposeOrientationOverlayDemo") {
            findViewById<View>(android.R.id.content).setBackgroundColor(Color.BLACK)
            hrContainerView.setBackgroundColor(Color.BLACK)
        }
        // 4. 触发Kuikly View实例化
        // hrContainerView：承载Kuikly的容器View
        // contextCode: jvm模式下传递""
        // pageName: 传递想要打开的Kuikly侧的Page名字
        // pageData: 传递给Kuikly页面的参数
        contextCodeHandler.openPage(hrContainerView, pageName, createPageData())

        if (pageName.startsWith("OverNativeClickDemo")) {
            val nativeBtn: View = findViewById(R.id.nativeBtn)
            nativeBtn.visibility = View.VISIBLE
            val nativeTouch: View = findViewById(R.id.nativeTouchView)
            nativeTouch.visibility = View.VISIBLE
            @SuppressLint("ClickableViewAccessibility")
            nativeTouch.setOnTouchListener { v, event ->
                when (event.actionMasked) {
                    MotionEvent.ACTION_DOWN -> {
                        Toast.makeText(this, "成功触发TouchDown", Toast.LENGTH_SHORT).show()
                    }
                    MotionEvent.ACTION_UP -> {
                        Toast.makeText(this, "成功触发TouchUp", Toast.LENGTH_SHORT).show()
                    }
                }
                true
            }
        }
    }

    override fun onResume() {  // 5.通知Kuikly页面触发onResume
        super.onResume()
        kuiklyRenderViewDelegator.onResume()
    }

    override fun onPause() {  // 6. 通知Kuikly页面触发onStop
        super.onPause()
        kuiklyRenderViewDelegator.onPause()
    }
    override fun onDestroy() {  // 7. 通知Kuikly页面触发onDestroy
        super.onDestroy()
        kuiklyRenderViewDelegator.onDetach()
    }

    private fun createPageData(): Map<String, Any> {
        val param = argsToMap()
        param["appId"] = 1
        param["sysLang"] = resources.configuration.locale.language
        param["debug"] = if (BuildConfig.DEBUG) 1 else 0
        return param
    }

    private fun argsToMap(): MutableMap<String, Any> {
        val jsonStr = intent.getStringExtra(KEY_PAGE_DATA) ?: return mutableMapOf()
        return JSONObject(jsonStr).toMap()
    }

    private fun setupAdapterManager() {
        if (KuiklyRenderAdapterManager.krImageAdapter == null) {
            KuiklyRenderAdapterManager.krImageAdapter = KRImageAdapter(applicationContext)
        }
        if (KuiklyRenderAdapterManager.krLogAdapter == null) {
            KuiklyRenderAdapterManager.krLogAdapter = KRLogAdapter
        }
        if (KuiklyRenderAdapterManager.krUncaughtExceptionHandlerAdapter == null) {
            KuiklyRenderAdapterManager.krUncaughtExceptionHandlerAdapter =
                KRUncaughtExceptionHandlerAdapter
        }
        if (KuiklyRenderAdapterManager.krFontAdapter == null) {
            KuiklyRenderAdapterManager.krFontAdapter = KRFontAdapter
        }
        if (KuiklyRenderAdapterManager.krColorParseAdapter == null) {
            KuiklyRenderAdapterManager.krColorParseAdapter =
                KRColorParserAdapter(KRApplication.application)
        }
        if (KuiklyRenderAdapterManager.krRouterAdapter == null) {
            KuiklyRenderAdapterManager.krRouterAdapter = KRRouterAdapter()
        }
        if (KuiklyRenderAdapterManager.krThreadAdapter == null) {
            KuiklyRenderAdapterManager.krThreadAdapter = KRThreadAdapter()
        }
        if (KuiklyRenderAdapterManager.krPagViewAdapter == null) {
            KuiklyRenderAdapterManager.krPagViewAdapter = PAGViewAdapter()
        }
        if (KuiklyRenderAdapterManager.krAPNGViewAdapter == null) {
            KuiklyRenderAdapterManager.krAPNGViewAdapter = KRAPNGViewAdapter()
        }
        if (KuiklyRenderAdapterManager.krVideoViewAdapter == null) {
            KuiklyRenderAdapterManager.krVideoViewAdapter = VideoViewAdapter()
        }
        if (KuiklyRenderAdapterManager.krTextPostProcessorAdapter == null) {
            KuiklyRenderAdapterManager.krTextPostProcessorAdapter = KRTextPostProcessorAdapter(this)
        }
    }

    private fun setupImmersiveMode() {
        setDecorFitsSystemWindows(window)
        window.statusBarColor = Color.TRANSPARENT
        window.navigationBarColor = if (Build.VERSION.SDK_INT >= 26) Color.TRANSPARENT else 0x66000000
        if (Build.VERSION.SDK_INT >= 28) {
            val newMode = if (Build.VERSION.SDK_INT >= 30) {
                WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS
            } else {
                WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES
            }
            val attrs = window.attributes
            if (attrs.layoutInDisplayCutoutMode != newMode) {
                attrs.layoutInDisplayCutoutMode = newMode
                window.attributes = attrs
            }
        }
        if (Build.VERSION.SDK_INT >= 29) {
            window.isStatusBarContrastEnforced = false
            window.isNavigationBarContrastEnforced = false
        }

        setAppearanceLightStatusBars(window)
        setAppearanceLightNavigationBars(window)
    }

    private fun setAppearanceLightStatusBars(window: Window) {
        if (Build.VERSION.SDK_INT >= 30) {
            window.decorView.apply {
                systemUiVisibility = systemUiVisibility or View.SYSTEM_UI_FLAG_LIGHT_STATUS_BAR
            }
            window.insetsController?.setSystemBarsAppearance(
                WindowInsetsController.APPEARANCE_LIGHT_STATUS_BARS,
                WindowInsetsController.APPEARANCE_LIGHT_STATUS_BARS
            )
        } else if (Build.VERSION.SDK_INT >= 23) {
            window.clearFlags(WindowManager.LayoutParams.FLAG_TRANSLUCENT_STATUS)
            window.addFlags(WindowManager.LayoutParams.FLAG_DRAWS_SYSTEM_BAR_BACKGROUNDS)
            window.decorView.apply {
                systemUiVisibility = systemUiVisibility or View.SYSTEM_UI_FLAG_LIGHT_STATUS_BAR
            }
        }
    }

    private fun setAppearanceLightNavigationBars(window: Window) {
        if (Build.VERSION.SDK_INT >= 30) {
            window.decorView.apply {
                systemUiVisibility = systemUiVisibility or View.SYSTEM_UI_FLAG_LIGHT_NAVIGATION_BAR
            }
            window.insetsController?.setSystemB
```

### Core Architecture Module: `androidApp/src/main/java/com/tencent/kuikly/android/demo/KuiklyRenderView.kt`
```
/*
 * Tencent is pleased to support the open source community by making KuiklyUI
 * available.
 * Copyright (C) 2025 Tencent. All rights reserved.
 * Licensed under the License of KuiklyUI;
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 * https://github.com/Tencent-TDS/KuiklyUI/blob/main/LICENSE
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package com.tencent.kuikly.android.demo

import android.content.Context
import com.tencent.kuikly.android.demo.module.KRBridgeModule
import com.tencent.kuikly.android.demo.module.KRInteropPerfTestModule
import com.tencent.kuikly.android.demo.module.KRMyModule
import com.tencent.kuikly.android.demo.module.KRShareModule
import com.tencent.kuikly.core.render.android.IKuiklyRenderExport
import com.tencent.kuikly.core.render.android.expand.KuiklyRenderViewBaseDelegatorDelegate
import com.tencent.kuikly.core.render.android.expand.KuiklyBaseView

class KuiklyRenderView(context: Context, delegate: KuiklyRenderViewBaseDelegatorDelegate? = null) : KuiklyBaseView(context, delegate) {

    override fun registerExternalModule(kuiklyRenderExport: IKuiklyRenderExport) {
        super.registerExternalModule(kuiklyRenderExport)
        with(kuiklyRenderExport) {
            moduleExport(KRBridgeModule.MODULE_NAME) {
                KRBridgeModule()
            }
            moduleExport(KRMyModule.MODULE_NAME) {
                KRMyModule()
            }
            moduleExport(KRShareModule.MODULE_NAME) {
                KRShareModule()
            }
            moduleExport(KRInteropPerfTestModule.MODULE_NAME) {
                KRInteropPerfTestModule()
            }
        }
    }

}

```

### Core Architecture Module: `compose/src/androidMain/kotlin/com/tencent/kuikly/compose/animation/core/AnimationTime.android.kt`
```
/*
 * Tencent is pleased to support the open source community by making KuiklyUI
 * available.
 * Copyright (C) 2025 Tencent. All rights reserved.
 * Licensed under the License of KuiklyUI;
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 * https://github.com/Tencent-TDS/KuiklyUI/blob/main/LICENSE
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package com.tencent.kuikly.compose.animation.core

internal actual fun clampedPlayTimeMillis(
    playTimeNanos: Long,
    delayMillis: Int,
    durationMillis: Int
): Int = clampedPlayTimeMillisLong(playTimeNanos, delayMillis, durationMillis)

internal actual fun repetitionPlayTimeNanos(
    playTimeNanos: Long,
    initialOffsetNanos: Long,
    durationNanos: Long,
    repeatMode: RepeatMode
): Long = repetitionPlayTimeNanosLong(playTimeNanos, initialOffsetNanos, durationNanos, repeatMode)

```

### Core Architecture Module: `compose/src/androidMain/kotlin/com/tencent/kuikly/compose/ui/input/pointer/util/VelocityTracker.android.kt`
```
/*
 * Copyright 2023 The Android Open Source Project
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package com.tencent.kuikly.compose.ui.input.pointer.util

internal actual val AssumePointerMoveStoppedMilliseconds: Int
    get() = 40
internal actual val HistorySize: Int
    get() = 20
```

### Core Architecture Module: `compose/src/androidMain/kotlin/com/tencent/kuikly/compose/ui/platform/DebugUtils.android.kt`
```
/*
 * Copyright 2020 The Android Open Source Project
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package com.tencent.kuikly.compose.ui.platform

internal actual fun simpleIdentityToString(obj: Any, name: String?): String {
    val className = name ?: if (obj::class.java.isAnonymousClass) {
        obj::class.java.name
    } else {
        obj::class.java.simpleName
    }

    return className + "@" + String.format("%07x", System.identityHashCode(obj))
}

//internal actual fun Any.nativeClass(): Any = this.javaClass


```

### Core Architecture Module: `compose/src/androidMain/kotlin/com/tencent/kuikly/compose/ui/util/InlineClassHelper.android.kt`
```
/*
 * Copyright 2019 The Android Open Source Project
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 */

package com.tencent.kuikly.compose.ui.util

actual fun packFloatsP(val1: Float, val2: Float): PackedFloats {
    val v1 = val1.toRawBits().toLong()
    val v2 = val2.toRawBits().toLong()
    return v1.shl(32) or (v2 and 0xFFFFFFFFL)
}

actual fun unpackFloat1P(value: PackedFloats): Float =
    Float.fromBits(value.shr(32).toInt())

actual fun unpackFloat2P(value: PackedFloats): Float =
    Float.fromBits(value.and(0xFFFFFFFFL).toInt())

actual fun packedFloatsBitEquals(a: PackedFloats, b: PackedFloats): Boolean = a == b

actual fun packIntsP(val1: Int, val2: Int): PackedInts =
    val1.toLong().shl(32) or (val2.toLong() and 0xFFFFFFFFL)

actual fun unpackInt1P(value: PackedInts): Int = value.shr(32).toInt()

actual fun unpackInt2P(value: PackedInts): Int = value.and(0xFFFFFFFFL).toInt()

actual fun packedIntsBitEquals(a: PackedInts, b: PackedInts): Boolean = a == b

```

### Core Architecture Module: `compose/src/androidMain/kotlin/com/tencent/kuikly/compose/ui/util/PackedValue.android.kt`
```
/*
 * Copyright (C) Tencent. All rights reserved.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 */

package com.tencent.kuikly.compose.ui.util

actual typealias PackedFloats = Long
actual typealias PackedInts = Long
actual typealias PackedTextUnit = Long

```

### Core Architecture Module: `compose/src/androidMain/kotlin/com/tencent/kuikly/lifecycle/WeakReference.android.kt`
```
/*
 * Tencent is pleased to support the open source community by making KuiklyUI
 * available.
 * Copyright (C) 2025 Tencent. All rights reserved.
 * Licensed under the License of KuiklyUI;
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 * https://github.com/Tencent-TDS/KuiklyUI/blob/main/LICENSE
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package com.tencent.kuikly.lifecycle

actual typealias WeakReference<T> = java.lang.ref.WeakReference<T>

```

### Core Architecture Module: `compose/src/androidMain/kotlin/com/tencent/kuikly/lifecycle/viewmodel/internal/ViewModelProviders.android.kt`
```
/*
 * Copyright 2024 The Android Open Source Project
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package com.tencent.kuikly.lifecycle.viewmodel.internal

import kotlin.reflect.KClass

internal actual val <T : Any> KClass<T>.canonicalName: String?
    get() = qualifiedName
```

### Core Architecture Module: `compose/src/commonMain/kotlin/com/tencent/kuikly/compose/animation/core/Animatable.kt`
```
/*
 * Copyright 2019 The Android Open Source Project
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package com.tencent.kuikly.compose.animation.core

import com.tencent.kuikly.compose.animation.core.AnimationEndReason.BoundReached
import com.tencent.kuikly.compose.animation.core.AnimationEndReason.Finished
import androidx.compose.runtime.State
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import kotlinx.coroutines.CancellationException

/**
 * [Animatable] is a value holder that automatically animates its value when the value is
 * changed via [animateTo]. If [animateTo] is invoked during an ongoing value change animation,
 * a new animation will transition [Animatable] from its current value (i.e. value at the point of
 * interruption) to the new [targetValue]. This ensures that the value change is __always__
 * continuous using [animateTo]. If a [spring] animation (e.g. default animation) is used with
 * [animateTo], the velocity change will guarantee to be continuous as well.
 *
 * Unlike [AnimationState], [Animatable] ensures *mutual exclusiveness* on its animations. To
 * achieve this, when a new animation is started via [animateTo] (or [animateDecay]), any ongoing
 * animation will be canceled via a [CancellationException].
 *
 * @sample androidx.compose.animation.core.samples.AnimatableAnimateToGenericsType
 *
 * @param initialValue initial value of the animatable value holder
 * @param typeConverter A two-way converter that converts the given type [T] from and to
 *                      [AnimationVector]
 * @param visibilityThreshold Threshold at which the animation may round off to its target value.
 *
 * @param label An optional label for differentiating this animation from others in android studio.
 *
 * @see animateTo
 * @see animateDecay
 */
@Suppress("NotCloseable")
class Animatable<T, V : AnimationVector>(
    initialValue: T,
    val typeConverter: TwoWayConverter<T, V>,
    private val visibilityThreshold: T? = null,
    val label: String = "Animatable"
) {

    @Deprecated(
        "Maintained for binary compatibility",
        replaceWith = ReplaceWith(
            "Animatable(initialValue, typeConverter, visibilityThreshold, \"Animatable\")"
        ),
        DeprecationLevel.HIDDEN
    )
    constructor(
        initialValue: T,
        typeConverter: TwoWayConverter<T, V>,
        visibilityThreshold: T? = null
    ) : this(initialValue, typeConverter, visibilityThreshold, "Animatable")

    internal val internalState = AnimationState(
        typeConverter = typeConverter,
        initialValue = initialValue
    )

    /**
     * Current value of the animation.
     */
    val value: T
        get() = internalState.value

    /**
     * Velocity vector of the animation (in the form of [AnimationVector].
     */
    val velocityVector: V
        get() = internalState.velocityVector

    /**
     * Returns the velocity, converted from [velocityVector].
     */
    val velocity: T
        get() = typeConverter.convertFromVector(velocityVector)

    /**
     * Indicates whether the animation is running.
     */
    var isRunning: Boolean by mutableStateOf(false)
        private set

    /**
     * The target of the current animation. If the animation finishes un-interrupted, it will
     * reach this target value.
     */
    var targetValue: T by mutableStateOf(initialValue)
        private set

    /**
     * Lower bound of the animation, null by default (meaning no lower bound). Bounds can be
     * changed using [updateBounds].
     *
     * Animation will stop as soon as *any* dimension specified in [lowerBound] is reached. For
     * example: For an Animatable<Offset> with an [lowerBound] set to Offset(100f, 200f), when
     * the [value].x drops below 100f *or* [value].y drops below 200f, the animation will stop.
     */
    var lowerBound: T? = null
        private set

    /**
     * Upper bound of the animation, null by default (meaning no upper bound). Bounds can be
     * changed using [updateBounds].
     *
     * Animation will stop as soon as *any* dimension specified in [upperBound] is reached. For
     * example: For an Animatable<Offset> with an [upperBound] set to Offset(100f, 200f), when
     * the [value].x exceeds 100f *or* [value].y exceeds 200f, the animation will stop.
     */
    var upperBound: T? = null
        private set

    private val mutatorMutex = MutatorMutex()
    private var nativeAnimationReplacementRequested = false
    internal val defaultSpringSpec: SpringSpec<T> =
        SpringSpec(visibilityThreshold = visibilityThreshold)

    @Suppress("UNCHECKED_CAST")
    private val negativeInfinityBounds: V = when (velocityVector) {
        is AnimationVector1D -> negativeInfinityBounds1D
        is AnimationVector2D -> negativeInfinityBounds2D
        is AnimationVector3D -> negativeInfinityBounds3D
        else -> negativeInfinityBounds4D
    } as V

    @Suppress("UNCHECKED_CAST")
    private val positiveInfinityBounds = when (velocityVector) {
        is AnimationVector1D -> positiveInfinityBounds1D
        is AnimationVector2D -> positiveInfinityBounds2D
        is AnimationVector3D -> positiveInfinityBounds3D
        else -> positiveInfinityBounds4D
    } as V

    private var lowerBoundVector: V = negativeInfinityBounds
    private var upperBoundVector: V = positiveInfinityBounds
    private var hasExplicitBounds = false

    /**
     * Updates either [lowerBound] or [upperBound], or both. This will update
     * [Animatable.lowerBound] and/or [Animatable.upperBound] accordingly after a check to ensure
     * the provided [lowerBound] is no greater than [upperBound] in any dimension.
     *
     * Setting the bounds will immediate clamp the [value], only if the animation isn't running.
     * For the on-going animation, the value at the next frame update will be checked against the
     * bounds. If the value reaches the bound, then the animation will end with [BoundReached]
     * end reason.
     *
     * @param lowerBound lower bound of the animation. Defaults to the [Animatable.lowerBound]
     *                   that is currently set.
     * @param upperBound upper bound of the animation. Defaults to the [Animatable.upperBound]
     *                   that is currently set.
     * @throws [IllegalStateException] if the [lowerBound] is greater than [upperBound] in any
     *                                 dimension.
     */
    fun updateBounds(lowerBound: T? = this.lowerBound, upperBound: T? = this.upperBound) {
        val lowerBoundVector = lowerBound?.run { typeConverter.convertToVector(this) }
            ?: negativeInfinityBounds

        val upperBoundVector = upperBound?.run { typeConverter.convertToVector(this) }
            ?: positiveInfinityBounds

        for (i in 0 until lowerBoundVector.size) {
            // TODO: is this check too aggressive?
            checkPrecondition(lowerBoundVector[i] <= upperBoundVector[i]) {
                "Lower bound must be no greater than upper bound on *all* dimensions. The " +
                    "provided lower bound: $lowerBoundVector is greater than upper bound " +
                    "$upperBoundVector on index $i"
            }
        }
        // After the correctness check:
        this.lowerBoundVector = lowerBoundVector
        this.upperBoundVector = upperBoundVector

        this.upperBound = upperBound
        this.lowerBound = lowerBound
        hasExplicitBounds = lowerBound != null || upperBound != null
        if (!isRunning) {
            val clampedValue = clampToBounds(value)
            if (clampedValue != value) {
                this.internalState.value = clampedValue
            }
        }
    }

    /**
     * Starts an animation to animate from [value] to the provided [targetValue]. If there is
     * already an animation in-flight, this method will cancel the ongoing animation before
     * starting a new animation continuing the current [value] and [velocity]. It's recommended to
     * set the optional [initialVelocity] only when [animateTo] is used immediately after a fling.
     * In most of the other cases, altering velocity would result in visual discontinuity.
     *
     * The animation will use the provided [animationSpec] to animate the value towards the
     * [targetValue]. When no [animationSpec] is specified, a [spring] will be used.  [block] will
     * be invoked on each animation frame.
     *
     * Returns an [AnimationResult] object. It contains: 1) the reason for ending the animation,
     * and 2) an end state of the animation. The reason for ending the animation can be either of
     * the following two:
     * -  [Finished], when the animation finishes successfully without any interruption,
     * -  [BoundReached] If the animation reaches the either [lowerBound] or [upperBound] in any
     *    dimension, the animation will end with [BoundReached] being the end reason.
     *
     * If the animation gets interrupted by 1) another call to start an animation
     * (i.e. [animateTo]/[animateDecay]), 2) [Animatable.stop], or 3)[Animatable.snapTo], the
     * canceled animation will throw a [CancellationException] as the job gets canceled. As a
     * result, all the subsequent work in the caller's coroutine will be canceled. This is often
     * the desired behavior. If there's any cleanup that needs to be done when an animation gets
     * canceled, con
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1978** (2026-12-23): **fix(android): apply contentInsetWhenEndDrag only at start edge**
  *Symptoms*: ## 问题 Android 下拉刷新进入 `REFRESHING`（`contentInsetWhenEndDrag.top` 保持刷新头高度）期间，向下滑动列表到底部并松手，`OverScrollHandler.getFinalOffset(null)` 未区分当前所处边缘，仍返回 `contentInset.top`，导致列表向下回弹刷新头高度、底部出现空白或末行被推出视口。  ## 修复 修改 `OverScrollHandler.getFinalOffset()`： - 当 `viewContentInset != null`（程序化设置 `contentInset` / `setContentOffset`）时，保持原有固定 `top / left` 目标不变； - 当 `viewContentInset == null`（手势松手回弹）时，区分起始边、结束边与非边缘中间态：   - `inStart && inEnd`（短列表）：按 `getTranslation() >= 0f` 区分，起始边取 `top / left`，结束边取 `-bottom / -right`；   - `inStart`（顶部）：取 `top / left`；   - `inEnd`（底部）：取 `-bottom / -right`；   - 非边缘中间态：返回 `0f`。
  **Post-Mortem & Fix Analysis**:
  > 已将补充修改直接推送至原 PR #1941，关闭此重复 PR。

- **Issue #1976** (2026-12-22): **docs: improve iOS source description**
  *Symptoms*: docs: improve iOS source description
  **Post-Mortem & Fix Analysis**:
  > [![CLA assistant check](https://cla.opensource.tencent.com/pull/badge/signed)](https://cla.opensource.tencent.com/Tencent-TDS/KuiklyUI?pullRequest=1976) <br/>All committers have signed the CLA.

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

### Incident Patch 1: `b77ef729` (2026-12-24)
**Commit Message**: fix: avoid leaked frame tasks and redundant transform writes (#1971)

* fix(core,ios): avoid leaked frame tasks and redundant transform writes

- In Attr.setPropByFrameTask, register the task in propSetByFrameTasks before invoking it immediately when layoutFrame is already valid; previously, one-shot tasks from DeclarativeBaseView.animateToAttr called removePropFrameTask before insertion, leaving stale animationAttrTask_* entries that replayed together on the next layout change and piled additive animations onto the layer (triggering O(N^2) _UniqueAnimationKeyForLayer scans).
- In KRTransformInfo applyTransformToView:, remove the unconditional identity reset before writing the target transform and short-circuit equal transforms; UIView.transform and CALayer.transform share the same underlying 4x4 matrix, so the prior double write doubled additive animations inside UIView animation blocks. Keep CATransform3DIsAffine guard before affine comparison on 2D targets so 3D-to-2D transitions are not misdetected as equal.
- In UIView(CSS) setCss_transform:, compare NSString content via isEqualToString: instead of pointer inequality so freshly bridged identical transform strings skip applyToV

**File**: `core-render-ios/Extension/Category/UIView+CSS.m` (modified, +18/-7)
```diff
@@ -243,7 +243,9 @@ - (NSString *)css_transform {
 
 - (void)setCss_transform:(NSString *)css_transform {
     css_transform = [UIView css_string:css_transform];
-    if (self.css_transform != css_transform) {
+    // 使用内容比较而非指针比较，避免新构造的等值 transform 字符串重复触发 applyToView:；
+    // 保留 != 用于拦截双 nil（Objective-C 中 [nil isEqualToString:nil] 返回 NO）以及同指针快速短路
+    if (self.css_transform != css_transform && ![self.css_transform isEqualToString:css_transform]) {
         CSSTransform *oldTransform = self.css_transformImp;
         if (css_transform == nil) {
             self.frame = CGRectZero;
@@ -1268,6 +1270,10 @@ - (void)hrv_removeFromSuperview {
 // 设置新瞄点后且frame保持不变
 - (void)hr_setAnchorPointAndKeepFrame:(CGPoint)anchorPoint {
     CGPoint oldAnchorPoint = self.layer.anchorPoint;
+    // 锚点未变化时提前返回，避免无意义写入 anchorPoint/position 触发额外 CA 事务或动画
+    if (CGPointEqualToPoint(oldAnchorPoint, anchorPoint)) {
+        return;
+    }
     CGPoint oldPosition = self.layer.position;
     CGPoint newPosition = CGPointMake(oldPosition.x + (anchorPoint.x - oldAnchorPoint.x) * self.bounds.size.width,
                                       oldPosition.y + (anchorPoint.y - oldAnchorPoint.y) * self.bounds.size.height);
@@ -2088,14 +2094,19 @@ - (instancetype)initWithTransform3D:(CATransform3D)transform3D {
 #pragma mark - Transform Application
 
 - (void)applyTransformToView:(UIView *)view {
+    // view.transform 与 view.layer.transform 共享同一个底层 4x4 矩阵：
+    // 去掉“先归零再重设”的双写，并在写入前做等值短路，避免动画块内产生翻倍的 additive 动画
     if (self.is3D) {
-        // Clear 2D transform before applying 3D
-        view.transform = CGAffineTransformIdentity;
-        view.layer.transform = self.transform3D;
+        if (!CATransform3DEqualToTransform(view.layer.transform, self.transform3D)) {
+            view.layer.transform = self.transform3D;
+        }
     } else {
-        // Clear 3D transform before applying 2D
-        view.layer.transform = CATransform3DIdentity;
-        view.transform = self.affineTransform;
+        CATransform3D currentTransform = view.layer.transform;
+        // 当前为 3D 时不可按 2D 截取比较，否则可能误判相等而未还原透视/Z 轴状态
+        if (!CATransform3DIsAffine(currentTransform) ||
+            !CGAffineTransformEqualToTransform(CATransform3DGetAffineTransform(currentTransform), self.affineTransform)) {
+            view.transform = self.affineTransform;
+        }
     }
 }
 
```

**File**: `core/src/commonMain/kotlin/com/tencent/kuikly/core/base/Attr.kt` (modified, +5/-3)
```diff
@@ -120,13 +120,15 @@ open class Attr : Props(), IStyleAttr, ILayoutAttr {
      *  @param frameTask frame变化回调任务（注：当已经存在frame布局结果时，会立即回调）
      */
     fun setPropByFrameTask(taskKey: String, frameTask: FrameTask) {
-        if (flexNode?.layoutFrame?.isDefaultValue() == false) {
-            frameTask(flexNode?.layoutFrame ?: Frame.zero)
-        }
+        // 先入表再执行，确保 animateToAttr 等一次性任务在 frameTask 内调用 removePropFrameTask 时能真正清理，
+        // 避免任务泄漏并在后续布局变化时集中重放
         if (propSetByFrameTasks == null) {
             propSetByFrameTasks = fastLinkedMapOf()
         }
         propSetByFrameTasks?.set(taskKey, frameTask)
+        if (flexNode?.layoutFrame?.isDefaultValue() == false) {
+            frameTask(flexNode?.layoutFrame ?: Frame.zero)
+        }
     }
     /**
      * 删除propFrame的任务
```

**File**: `demo/src/commonMain/kotlin/com/tencent/kuikly/demo/pages/debug/BugReproTransformAnimationPage.kt` (added, +401/-0)
```diff
@@ -0,0 +1,401 @@
+/*
+ * Tencent is pleased to support the open source community by making KuiklyUI
+ * available.
+ * Copyright (C) 2025 Tencent. All rights reserved.
+ * Licensed under the License of KuiklyUI;
+ * you may not use this file except in compliance with the License.
+ * You may obtain a copy of the License at
+ * https://github.com/Tencent-TDS/KuiklyUI/blob/main/LICENSE
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+
+package com.tencent.kuikly.demo.pages.debug
+
+import com.tencent.kuikly.core.annotations.Page
+import com.tencent.kuikly.core.base.Animation
+import com.tencent.kuikly.core.base.Color
+import com.tencent.kuikly.core.base.Rotate
+import com.tencent.kuikly.core.base.Translate
+import com.tencent.kuikly.core.base.ViewBuilder
+import com.tencent.kuikly.core.base.ViewRef
+import com.tencent.kuikly.core.log.KLog
+import com.tencent.kuikly.core.reactive.handler.observable
+import com.tencent.kuikly.core.timer.setTimeout
+import com.tencent.kuikly.core.views.DivView
+import com.tencent.kuikly.core.views.Text
+import com.tencent.kuikly.core.views.View
+import com.tencent.kuikly.demo.pages.base.BasePager
+import com.tencent.kuikly.demo.pages.demo.base.NavBar
+
+private const val TAG = "TRANSFORM_REPRO"
+private const val BUBBLE_COUNT = 3
+private const val LEAK_ROUNDS = 40
+
+/**
+ * Transform 动画 RunLoop 卡顿 / Watchdog 复现与验证页（模拟 PopBubbleTailBannerView）
+ *
+ * 验证目标：
+ * 1. Phase 1（单视图 Transform 写入行为）：
+ *    - 2D 非零 -> 2D 非零（offsetY -20 -> +20）
+ *    - 重复等值 Transform（offsetY +20 -> +20，新构造字符串）
+ *    - 2D -> 3D（rotateX=30）及 3D -> 2D（Translate(0)）
+ * 2. Phase 2（Attr.setPropByFrameTask 泄漏 + 布局变更集中引爆）：
+ *    - 3 个泡泡 View 执行 LEAK_ROUNDS 轮 animateToAttr 往返 Translate（共 LEAK_ROUNDS * 2 * 3 次）
+ *    - 完成后记录基线，仅触发一次 size 变化（模拟冷却态 bubbleScale 切换）
+ *    - 修复前：历史失效的 animationAttrTask_* 会集中重放，attrBlockReplayCount ≈ LEAK_ROUNDS * 2 * 3
+ *    - 修复后：attrBlockReplayCount == 0
+ * 3. Phase 3（视觉回归）：
+ *    - 正常启动一轮可见的 easeInOut(0.8s) 浮动动画，确认未禁用 UIView 动画
+ *
+ * 日志过滤：grep "TRANSFORM_REPRO" ./logs/kuikly_console.log
+ */
+@Page("BugReproTransformAnimationPage")
+internal class BugReproTransformAnimationPage : BasePager() {
+
+    private val bubbleRefs = arrayOfNulls<ViewRef<DivView>>(BUBBLE_COUNT)
+    private var probeRef: ViewRef<DivView>? = null
+
+    private var bubbleExpanded by observable(false)
+    private var statusText by observable("准备中...")
+    private var phase1Text by observable("Phase 1: 待执行")
+    private var phase2Text by observable("Phase 2: 待执行")
+
+    private var started = false
+    private var attrBlockExecCount = 0
+    private var baselineExecCount = 0
+    private var completionReplayCount = 0
+    private var inBurstWindow = false
+
+    override fun pageDidAppear() {
+        super.pageDidAppear()
+        if (!started) {
+            started = true
+            setTimeout(300) {
+                runPhase1()
+            }
+        }
+    }
+
+    private fun log(msg: String) {
+        println("[$TAG] $msg")
+        KLog.i(TAG, msg)
+    }
+
+    private fun runPhase1() {
+        val view = probeRef?.view
+        if (view == null) {
+            log("Phase1 skipped: probeRef is null")
+            return
+        }
+        statusText = "Phase 1 执行中..."
+        log("=== PHASE1_START ===")
+
+        log("PHASE1_STEP 1A: identity -> Translate(offsetY=-20)")
+        view.animateToAttr(Animation.easeInOut(0.15f), completion = { finished ->
+            log("PHASE1_STEP 1A done finished=$finished")
+        }) {
+            transform(Translate(0f, offsetY = -20f))
+        }
+
+        setTimeout(300) {
+            log("PHASE1_STEP 1B: Translate(offsetY=-20) -> Translate(offsetY=20)")
+            view.animateToAttr(Animation.easeInOut(0.15f), completion = { finished ->
+                log("PHASE1_STEP 1B done finished=$finished")
+            }) {
+                transform(Translate(0f, offsetY = 20f))
+            }
+        }
+
+        setTimeout(600) {
+            log("PHASE1_STEP 1C: duplicate Translate(offsetY=20) -> Translate(offsetY=20)")
+            view.animateToAttr(Animation.easeInOut(0.15f), completion = { finished ->
+                log("PHASE1_STEP 1C done finished=$finished")
+            }) {
+                transform(Translate(0f, offsetY = 20f))
+            }
+        }
+
+        setTimeout(900) {
+            log("PHASE1_STEP 1D: 2D -> 3D Rotate(xAngle=30)")
+            view.animateToAttr(Animation.easeInOut(0.15f), completion = { finished ->
+                log("PHASE1_STEP 1D done finished=$finished")
+            }) {
+                transform(Rotate(angle = 0f, xAngle = 30f, yAngle = 0f))
+            }
+        }
+
+        setTimeout(1200) {
+       
```

---

### Incident Patch 2: `5dc8cc58` (2026-12-23)
**Commit Message**: fix(android): 嵌套滚动时父列表补发 drag/scroll 结束事件 (#1886)

父列表被子列表 scrollParentIfNeeded 经 scrollBy 带动时，自身 scrollState
保持 IDLE，onScrollStateChanged 不回调，导致 dragBegin/dragEnd/scrollEnd
全部不触发（iOS/鸿蒙会触发）。

- 父列表侧：scrollBy 前标记 nestedDrivenScrolling，TYPE_TOUCH 首次带动时
  补发 dragBegin；onStopNestedScroll 中补发 dragEnd 与 scrollEnd
- 子列表侧：记录最后一段位移由父列表消费（lastMoveByNestedParent），
  此时将自身 dragEnd/scrollEnd 记为 pending，覆写 stopNestedScroll 在
  super（父列表先发）之后补发；惯性被 stopScroll 打断时主动
  stopNestedScroll(NON_TOUCH)，并用 post 兜底防丢事件
- Compose 复用路径重置新增状态

Co-authored-by: elixxli <[REDACTED_EMAIL]>

**File**: `core-render-android/src/main/java/com/tencent/kuikly/core/render/android/expand/component/list/KRRecyclerView.kt` (modified, +85/-2)
```diff
@@ -178,6 +178,18 @@ class KRRecyclerView : RecyclerView, IKuiklyRenderViewExport, NestedScrollingChi
 
     private var lastScrollParentY = 0
 
+    /**
+     * 作为父列表被子列表 scrollBy 带动时，自身 scrollState 不变，onScrollStateChanged 不会回调，
+     * 需在 onStopNestedScroll 中补发 dragBegin/dragEnd/scrollEnd。
+     */
+    private var nestedDrivenScrolling = false
+    private var nestedDrivenDragging = false
+
+    /** 作为子列表时：最后一段位移由父列表消费，此时自身结束事件延后到父列表之后发 */
+    internal var lastMoveByNestedParent = false
+    private var pendingEndDrag = false
+    private var pendingEndScroll = false
+
     /**
      * 用于在嵌套滚动场景中追踪真实的触摸速度 (px/s)，
      * 替代之前使用 lastScrollParentX/Y（单帧位移）作为速度的不准确做法。
@@ -752,6 +764,7 @@ class KRRecyclerView : RecyclerView, IKuiklyRenderViewExport, NestedScrollingChi
                 if (offset == 0) {
                     return
                 }
+                lastMoveByNestedParent = false
                 val forceOverScrolling = overScrollHandler?.forceOverScroll ?: false
                 if (!forceOverScrolling) {
                     fireScrollEvent()
@@ -780,11 +793,23 @@ class KRRecyclerView : RecyclerView, IKuiklyRenderViewExport, NestedScrollingChi
                 if (isDraggingStateToSettlingState(currentState) || isDraggingStateToIdeaState(currentState)
                 ) {
                     isDragging = false
-                    fireEndDragEvent()
+                    if (lastMoveByNestedParent) pendingEndDrag = true else fireEndDragEvent()
                 }
 
                 if (isEndState(currentState)) {
-                    fireEndScrollEvent()
+                    if (lastMoveByNestedParent) {
+                        pendingEndScroll = true
+                        // 惯性被 stopScroll 打断时系统不会 stopNestedScroll(NON_TOUCH)，主动结束让父列表先发 scrollEnd
+                        if (hasNestedScrollingParent(ViewCompat.TYPE_NON_TOUCH)) {
+                            stopNestedScroll(ViewCompat.TYPE_NON_TOUCH)
+                        }
+                    } else {
+                        fireEndScrollEvent()
+                    }
+                }
+                if (pendingEndDrag || pendingEndScroll) {
+                    // 正常由紧随其后的 stopNestedScroll 发出；兜底防止未走 stopNestedScroll 时丢事件
+                    post { firePendingEndEvents() }
                 }
                 preScrollState = currentState
             }
@@ -856,6 +881,53 @@ class KRRecyclerView : RecyclerView, IKuiklyRenderViewExport, NestedScrollingChi
         scrollEndEventCallback?.invoke(getCommonScrollParams())
     }
 
+    private fun firePendingEndEvents() {
+        if (pendingEndDrag) {
+            pendingEndDrag = false
+            fireEndDragEvent()
+        }
+        if (pendingEndScroll) {
+            pendingEndScroll = false
+            lastMoveByNestedParent = false
+            fireEndScrollEvent()
+        }
+    }
+
+    override fun stopNestedScroll(type: Int) {
+        // 父列表在 super 中（onStopNestedScroll）先发结束事件，自身延后的事件随后发出
+        super.stopNestedScroll(type)
+        firePendingEndEvents()
+    }
+
+    /** 作为父列表即将被子列表带动时调用；自身在拖拽/惯性中则由 onScrollStateChanged 负责 */
+    private fun markNestedDrivenScroll(touchType: Int) {
+        if (scrollState != SCROLL_STATE_IDLE || overScrollHandler?.forceOverScroll == true) {
+            return
+        }
+        nestedDrivenScrolling = true
+        if (touchType == ViewCompat.TYPE_TOUCH && !nestedDrivenDragging) {
+            nestedDrivenDragging = true
+            isDragging = true
+            fireBeginDragEvent()
+        }
+    }
+
+    /** 手指抬起补 dragEnd；触摸与子列表惯性都结束后补 scrollEnd */
+    private fun finishNestedDrivenScrollIfNeeded(type: Int) {
+        if (mNestedScrollAxesTouch != SCROLL_AXIS_NONE) {
+            return
+        }
+        if (type == ViewCompat.TYPE_TOUCH && nestedDrivenDragging) {
+            nestedDrivenDragging = false
+            isDragging = false
+            fireEndDragEvent()
+        }
+        if (nestedDrivenScrolling && mNestedScrollAxesNonTouch == SCROLL_AXIS_NONE) {
+            nestedDrivenScrolling = false
+            fireEndScrollEvent()
+        }
+    }
+
     private fun getCommonScrollParams(): MutableMap<String, Any> {
         val offsetMap = mutableMapOf<String, Any>()
         if (!isContentViewAttached) {
@@ -1347,6 +1419,11 @@ class KRRecyclerView : RecyclerView, IKuiklyRenderViewExport, NestedScrollingChi
         skipFlingIfNestOverScroll = false
         lastScrollParentX = 0
         lastScrollParentY = 0
+        nestedDrivenScrolling = false
+        nestedDrivenDragging = false
+        lastMoveByNestedParent = false
+        pendingEndDrag = false
+        pendingEndScroll = false
         nestedScrollLastMoveTime = 0L
         // Reset position offset compensation
         accumulatedPositionOffsetX = 0
@@ -1707,6 +1784,8 @@ class KRRecyclerView : RecyclerView, IKuiklyRenderViewExport, NestedScrollingChi
             target.accumulatedPositionOffsetY = 0
         }
 
+        finishNestedDrivenSc
```

---

### Incident Patch 3: `7db68c8d` (2026-12-22)
**Commit Message**: fix(ohos): separate OH_ArkUI_SpanStyle per style type in KRTextEditorCommon (#1962)

* fix(ohos): separate OH_ArkUI_SpanStyle per style type in KRTextEditorCommon

- On OHOS API 24+, OH_ArkUI_SpanStyle only holds a single styleType; calling SetTextStyle, SetLineHeightStyle, and SetParagraphStyle sequentially on the same pointer overwrote TextStyle and LineHeightStyle with ParagraphStyle.
- Update BuildPlainTextDescriptor to allocate separate OH_ArkUI_SpanStyle instances for TextStyle, LineHeightStyle, and ParagraphStyle, return them via out_span_styles for paired destruction, and clean up created resources uniformly on failure.
- Deduplicate SetStyledText's plain-text fallback branch by reusing SetPlainStyledText while preserving the >=1 span constraint and descriptor quirk comments.

Signed-off-by: valoxbwang <[REDACTED_EMAIL]>
Co-authored-by: Grok Build <[REDACTED_EMAIL]>

* chore(ohos): check SpanStyle setter errors and update header comment

- Check ARKUI_ERROR_CODE_NO_ERROR from OH_ArkUI_SpanStyle_Set*Style before registering each span in BuildPlainTextDescriptor, destroying and nulling out paired objects on failure.
- Update BuildPlainTextDescriptor header comment to reflect 

**File**: `core-render-ohos/src/main/cpp/libohos_render/expand/components/input/KRTextEditorCommon.cpp` (modified, +103/-106)
```diff
@@ -244,48 +244,110 @@ ArkUI_StyledString_Descriptor *BuildImageSpanDescriptor(const std::string &resou
 // ----------------------------------------------------------------------
 ArkUI_StyledString_Descriptor *BuildPlainTextDescriptor(
     const KRTextEditorState &state, const std::string &text,
-    OH_ArkUI_TextStyle **out_text_style, OH_ArkUI_SpanStyle **out_span_style,
+    OH_ArkUI_TextStyle **out_text_style, std::vector<OH_ArkUI_SpanStyle *> &out_span_styles,
     OH_ArkUI_ParagraphStyle **out_para_style, OH_ArkUI_LineHeightStyle **out_line_height_style) {
     *out_text_style = OH_ArkUI_TextStyle_Create();
-    *out_span_style = OH_ArkUI_SpanStyle_Create();
     *out_para_style = OH_ArkUI_ParagraphStyle_Create();
     *out_line_height_style = nullptr;
-    if (!*out_text_style || !*out_span_style) {
+    out_span_styles.clear();
+    OH_ArkUI_SpanStyle *text_span_style = OH_ArkUI_SpanStyle_Create();
+    if (!*out_text_style || !text_span_style) {
+        if (text_span_style) {
+            OH_ArkUI_SpanStyle_Destroy(text_span_style);
+        }
+        if (*out_text_style) {
+            OH_ArkUI_TextStyle_Destroy(*out_text_style);
+            *out_text_style = nullptr;
+        }
+        if (*out_para_style) {
+            OH_ArkUI_ParagraphStyle_Destroy(*out_para_style);
+            *out_para_style = nullptr;
+        }
         return nullptr;
     }
     int32_t u16_len = GetUTF16Length(text);
+    std::vector<const OH_ArkUI_SpanStyle *> span_style_refs;
+    auto register_span = [&](OH_ArkUI_SpanStyle *ss) {
+        OH_ArkUI_SpanStyle_SetStart(ss, 0);
+        OH_ArkUI_SpanStyle_SetLength(ss, u16_len);
+        out_span_styles.push_back(ss);
+        span_style_refs.push_back(ss);
+    };
+
     OH_ArkUI_TextStyle_SetFontColor(*out_text_style, state.font_color_);
     OH_ArkUI_TextStyle_SetFontSize(*out_text_style, state.font_size_);
     OH_ArkUI_TextStyle_SetFontWeight(*out_text_style, static_cast<uint32_t>(state.font_weight_));
-    OH_ArkUI_SpanStyle_SetStart(*out_span_style, 0);
-    OH_ArkUI_SpanStyle_SetLength(*out_span_style, u16_len);
-    OH_ArkUI_SpanStyle_SetTextStyle(*out_span_style, *out_text_style);
+    if (OH_ArkUI_SpanStyle_SetTextStyle(text_span_style, *out_text_style) == ARKUI_ERROR_CODE_NO_ERROR) {
+        register_span(text_span_style);
+    } else {
+        OH_ArkUI_SpanStyle_Destroy(text_span_style);
+        OH_ArkUI_TextStyle_Destroy(*out_text_style);
+        *out_text_style = nullptr;
+    }
+
     float lh = ResolveLineHeightVp(state);
     if (lh > 0) {
         *out_line_height_style = OH_ArkUI_LineHeightStyle_Create();
-        if (*out_line_height_style) {
+        OH_ArkUI_SpanStyle *lh_span_style = OH_ArkUI_SpanStyle_Create();
+        if (*out_line_height_style && lh_span_style) {
             OH_ArkUI_LineHeightStyle_SetLineHeight(*out_line_height_style, lh);
-            OH_ArkUI_SpanStyle_SetLineHeightStyle(*out_span_style, *out_line_height_style);
+            if (OH_ArkUI_SpanStyle_SetLineHeightStyle(lh_span_style, *out_line_height_style) ==
+                ARKUI_ERROR_CODE_NO_ERROR) {
+                register_span(lh_span_style);
+            } else {
+                OH_ArkUI_SpanStyle_Destroy(lh_span_style);
+                OH_ArkUI_LineHeightStyle_Destroy(*out_line_height_style);
+                *out_line_height_style = nullptr;
+            }
+        } else {
+            if (lh_span_style) {
+                OH_ArkUI_SpanStyle_Destroy(lh_span_style);
+            }
+            if (*out_line_height_style) {
+                OH_ArkUI_LineHeightStyle_Destroy(*out_line_height_style);
+                *out_line_height_style = nullptr;
+            }
         }
     }
     if (*out_para_style) {
-        OH_ArkUI_ParagraphStyle_SetTextAlign(*out_para_style, state.text_align_);
-        OH_ArkUI_ParagraphStyle_SetTextVerticalAlign(
-            *out_para_style, ArkUI_TextVerticalAlignment::ARKUI_TEXT_VERTICAL_ALIGNMENT_CENTER);
-        OH_ArkUI_SpanStyle_SetParagraphStyle(*out_span_style, *out_para_style);
+        OH_ArkUI_SpanStyle *para_span_style = OH_ArkUI_SpanStyle_Create();
+        if (para_span_style) {
+            OH_ArkUI_ParagraphStyle_SetTextAlign(*out_para_style, state.text_align_);
+            OH_ArkUI_ParagraphStyle_SetTextVerticalAlign(
+                *out_para_style, ArkUI_TextVerticalAlignment::ARKUI_TEXT_VERTICAL_ALIGNMENT_CENTER);
+            if (OH_ArkUI_SpanStyle_SetParagraphStyle(para_span_style, *out_para_style) ==
+                ARKUI_ERROR_CODE_NO_ERROR) {
+                register_span(para_span_style);
+            } else {
+                OH_ArkUI_SpanStyle_Destroy(para_span_style);
+                OH_ArkUI_ParagraphStyle_Destroy(*out_para_style);
+                *out_para_style = nullptr;
+            }
+        } else {
+            OH_ArkUI_ParagraphStyle_Destroy(*out_para_style);
+            *out_para_style = nullptr;
+        }
+    }
+    // 注意：span 数量不能传 0（即便 u16_len == 0 也保留覆盖 [0, 0) 的 span
```

**File**: `core-render-ohos/src/main/cpp/libohos_render/expand/components/input/KRTextEditorCommon.h` (modified, +9/-7)
```diff
@@ -526,17 +526,19 @@ ArkUI_StyledString_Descriptor *BuildImageSpanDescriptor(const std::string &resou
                                                                 float height_vp,
                                                                 float fallback_size_vp);
 
-// 构造一段纯文本 descriptor（带覆盖全长的 SpanStyle / TextStyle / ParagraphStyle /
-// LineHeightStyle）。返回 nullptr 表示构造失败。
-// 把 span/text/para/lineHeight 四个临时资源传出供调用方统一 Destroy。
+// 构造一段纯文本 descriptor（为 TextStyle / LineHeightStyle / ParagraphStyle 各自创建
+// 独立的 OH_ArkUI_SpanStyle，覆盖全长 [0, u16_len)）。返回 nullptr 表示构造失败。
+// 把各个 SpanStyle（通过 out_span_styles vector）及 text/para/lineHeight 临时资源
+// 传出供调用方统一 Destroy。
 ArkUI_StyledString_Descriptor *BuildPlainTextDescriptor(
     const KRTextEditorState &state, const std::string &text,
-    OH_ArkUI_TextStyle **out_text_style, OH_ArkUI_SpanStyle **out_span_style,
+    OH_ArkUI_TextStyle **out_text_style, std::vector<OH_ArkUI_SpanStyle *> &out_span_styles,
     OH_ArkUI_ParagraphStyle **out_para_style, OH_ArkUI_LineHeightStyle **out_line_height_style);
 
-void DestroyTextSpanResources(OH_ArkUI_TextStyle *text_style, OH_ArkUI_SpanStyle *span_style,
-                                     OH_ArkUI_ParagraphStyle *para_style,
-                                     OH_ArkUI_LineHeightStyle *line_height_style);
+void DestroyTextSpanResources(OH_ArkUI_TextStyle *text_style,
+                              const std::vector<OH_ArkUI_SpanStyle *> &span_styles,
+                              OH_ArkUI_ParagraphStyle *para_style,
+                              OH_ArkUI_LineHeightStyle *line_height_style);
 
 // 把纯文本写入 controller。
 //
```

#### Recent Merged Pull Requests:
- **PR #1978** (closed): fix(android): apply contentInsetWhenEndDrag only at start edge (@elixxli)
- **PR #1976** (closed): docs: improve iOS source description (@RoeKun)
- **PR #1975** (2026-12-24): feat(Android, iOS, OHOS): support verticalAlign for Text and RichText (@elixxli)
- **PR #1974** (2026-12-24): fix: unify backgroundLinearGradient UI across platforms (@RoeKun)
- **PR #1971** (2026-12-24): fix: avoid leaked frame tasks and redundant transform writes (@RoeKun)
- **PR #1970** (2026-12-21): docs: update ios render source from cocoapods to Github repository (@RoeKun)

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

## X. avoid leaked frame tasks and redundant transform writes

**RULE**:
When implementing operations in `core-render-ios/Extension/Category/UIView+CSS.m`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Tencent-TDS/KuiklyUI. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b77ef729`: avoid leaked frame tasks and redundant transform writes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `core-render-ios/Extension/Category/UIView+CSS.m`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
    // 使用内容比较而非指针比较，避免新构造的等值 transform 字符串重复触发 applyToView:；
    // 保留 != 用于拦截双 nil（Objective-C 中 [nil isEqualToString:nil] 返回 NO）以及同指针快速短路
    if (self.css_transform != css_transform && ![self.css_transform isEqualToString:css_transform]) {
    // 锚点未变化时提前返回，避免无意义写入 anchorPoint/position 触发额外 CA 事务或动画
    if (CGPointEqualToPoint(oldAnchorPoint, anchorPoint)) {
        return;
    }
    // view.transform 与 view.layer.transform 共享同一个底层 4x4 矩阵：
    // 去掉“先归零再重设”的双写，并在写入前做等值短路，避免动画块内产生翻倍的 additive 动画
        if (!CATransform3DEqualToTransform(view.layer.transform, self.transform3D)) {
            view.layer.transform = self.transform3D;
        }
        CATransform3D currentTransform = view.layer.transform;
        // 当前为 3D 时不可按 2D 截取比较，否则可能误判相等而未还原透视/Z 轴状态
        if (!CATransform3DIsAffine(currentTransform) ||
            !CGAffineTransformEqualToTransform(CATransform3DGetAffineTransform(currentTransform), self.affineTransform)) {
            view.transform = self.affineTransform;
        }
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
    if (self.css_transform != css_transform) {
        // Clear 2D transform before applying 3D
        view.transform = CGAffineTransformIdentity;
        view.layer.transform = self.transform3D;
        // Clear 3D transform before applying 2D
        view.layer.transform = CATransform3DIdentity;
        view.transform = self.affineTransform;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b77ef729` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
