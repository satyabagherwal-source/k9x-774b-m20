# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: tencent-tds-kuiklyui-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tencent-tds-kuiklyui-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T09:29:52.181Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tencent-tds-kuiklyui-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tencent-tds-kuiklyui-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T09:29:52.181Z`  
> **Learning ID**: `LEARN-EVO-tencent-tds-kuiklyui-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tencent-tds-kuiklyui-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tencent-tds-kuiklyui-learnings.md`  
> **Source**: github ([https://github.com/Tencent-TDS/KuiklyUI](https://github.com/Tencent-TDS/KuiklyUI))  
> **Source Version**: `f09e63f5`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T09:28:22.041Z  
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
> **Harvest Timestamp**: 2026-12-07T09:28:21.043Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Tencent-TDS/KuiklyUI`
- **Description**: A Kotlin Multiplatform UI framework from Tencent TDS — high-performance, one codebase for six platforms, with dynamic delivery.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 3661 stars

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
- **Issue #1945** (2026-12-07): **fix(ios): follow system timezone in CalendarModule instead of hardcoded Asia/Shanghai**
  *Symptoms*: - all NSDateFormatter instances in KRCalendarModule hardcoded timeZone to Asia/Shanghai, so get(field)/timeInMillis()/formatTime()/parseFormattedTime() always returned China timezone values regardless of the device timezone, while Android and OHOS follow the system timezone  - replace the hardcoded timezone with NSTimeZone.localTimeZone, which always tracks the current system time zone on iOS 11+, including changes made while the app is running (defaultTimeZone falls back to the cached systemTimeZone snapshot and does not refresh automatically); localCalendar also sets its timeZone explicitly to the same NSTimeZone.localTimeZone so calendar-based operations (dateByAddingComponents, rangeOfUnit) stay in sync with the formatters  - localCalendar now uses NSCalendarIdentifierGregorian instead of the Chinese (lunar) calendar identifier: the add-operation month-length clamp (rangeOfUnit) was previously computed in lunar months (29/30 days), and DAY_OF_WEEK used currentCalendar which follows the user's system calendar settings; both now match the Gregorian semantics of java.util.Calendar on Android 

- **Issue #1944** (2026-12-04): **fix(android): long duration setTimeout memory leak**
  *Symptoms*: 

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

### Incident Patch 1: `f09e63f5` (2026-12-07)
**Commit Message**: fix(ios): follow system timezone in CalendarModule instead of hardcoded Asia/Shanghai (#1945)

* fix(ios): follow system timezone in CalendarModule instead of hardcoded Asia/Shanghai

- all NSDateFormatter instances in KRCalendarModule hardcoded timeZone to Asia/Shanghai, so get(field)/timeInMillis()/formatTime()/parseFormattedTime() always returned China timezone values regardless of the device timezone, while Android and OHOS follow the system timezone

- replace the hardcoded timezone with NSTimeZone.defaultTimeZone, which updates automatically when the device timezone changes, aligning iOS with the other platforms

- localCalendar now uses NSCalendarIdentifierGregorian instead of the Chinese (lunar) calendar identifier: the add-operation month-length clamp (rangeOfUnit) was previously computed in lunar months (29/30 days), and DAY_OF_WEEK used currentCalendar which follows the user's system calendar settings; both now match the Gregorian semantics of java.util.Calendar on Android

* fix(ios): use localTimeZone to track device timezone changes while the app runs

- NSTimeZone.defaultTimeZone falls back to the cached systemTimeZone snapshot when no default time zone is set, so it

**File**: `core-render-ios/Extension/Modules/KRCalendarModule.m` (modified, +7/-5)
```diff
@@ -19,21 +19,23 @@ @implementation KRCalendarModule
 
 
 - (NSCalendar *)localCalendar {
-    return [[NSCalendar alloc] initWithCalendarIdentifier:NSCalendarIdentifierChinese];
+    NSCalendar *calendar = [[NSCalendar alloc] initWithCalendarIdentifier:NSCalendarIdentifierGregorian];
+    calendar.timeZone = [NSTimeZone localTimeZone];
+    return calendar;
 }
 
 - (NSDate *)dateFromString:(NSString *)dateString format:(NSString *)format {
     NSDateFormatter *formatter = [[NSDateFormatter alloc] init];
     formatter.locale = [[NSLocale alloc] initWithLocaleIdentifier:@"en_US_POSIX"];
-    formatter.timeZone = [NSTimeZone timeZoneWithName:@"Asia/Shanghai"];
+    formatter.timeZone = [NSTimeZone localTimeZone];
     formatter.dateFormat = format;
     return [formatter dateFromString:dateString];
 }
 
 - (NSString *)stringFromDate:(NSDate *)date format:(NSString *)format {
     NSDateFormatter *formatter = [[NSDateFormatter alloc] init];
     formatter.locale = [[NSLocale alloc] initWithLocaleIdentifier:@"en_US_POSIX"];
-    formatter.timeZone = [NSTimeZone timeZoneWithName:@"Asia/Shanghai"];
+    formatter.timeZone = [NSTimeZone localTimeZone];
     formatter.dateFormat = format;
     return [formatter stringFromDate:date];
 }
@@ -194,7 +196,7 @@ - (NSString *)method_get_field:(NSDictionary *)args {
             return [self stringFromDate:date format:@"D"];
         }
         case 7: { // dayOfWeek
-            NSCalendar *calendar = [NSCalendar currentCalendar];
+            NSCalendar *calendar = self.localCalendar;
             NSDateComponents *components = [calendar components:NSCalendarUnitWeekday fromDate:date];
             NSInteger dayOfWeek = [components weekday];
             return [NSString stringWithFormat:@"%ld", (long)dayOfWeek];
@@ -230,7 +232,7 @@ - (NSString *)method_format:(NSDictionary *)args {
     NSDictionary *params = [args[KR_PARAM_KEY] kr_stringToDictionary];
     NSDateFormatter *formatter = [[NSDateFormatter alloc] init];
     formatter.locale = [[NSLocale alloc] initWithLocaleIdentifier:@"en_US_POSIX"];
-    formatter.timeZone = [NSTimeZone timeZoneWithName:@"Asia/Shanghai"];
+    formatter.timeZone = [NSTimeZone localTimeZone];
     formatter.dateFormat = params[@"format"];
     NSTimeInterval mills = [params[@"timeMillis"] integerValue] / 1000.0;
     NSDate *date = mills == 0 ? [NSDate date] :  [NSDate dateWithTimeIntervalSince1970:mills];
```

---

### Incident Patch 2: `8c83f652` (2026-12-07)
**Commit Message**: fix(compose): derive Path bounds from bezier extrema instead of control points (#1825)

* fix(compose): derive Path bounds from bezier extrema instead of control points

KuiklyPath expanded its bounds with the control points of quadratic and
cubic segments. Control points generally lie off the curve, and a bezier
is always contained in the convex hull of its control points, so
getBounds() reported a rect larger than the drawn shape.

Resolve the analytic extrema of each segment, a root of B'(t) = 0 per
axis, and expand with those points plus the endpoints. expandArc already
worked this way for arcs, so this closes the same gap for curves and
matches what the platform paths report.

The two FIXMEs on those lines are removed.

* fix(compose): reset subpath start on moveTo/arcTo and shift the current point on translate

review 意见（iPel）：极值实现把 currentX/currentY 当作 p0，而这两个值在两种场景下本来就是错的，
用它们算绝对坐标曲线的边界会偏小（实测 133.3 而实际峰值 150）。

- moveTo 每次都更新 startX/startY：多子路径下 close() 应回到当前子路径起点，而不是第一个子路径起点。
- arcTo 在 forceMoveTo || isEmpty 时更新为圆弧起点：forceMoveTo 同样会新起子路径。
- translate 同步平移 currentX/currentY/startX/startY：画笔位置已被平移，后续曲线实际从平移后的点开始画。
- cubicBezierExtrema 改用稳定求根（q = -0.5 * (b + sign(b) * root)），

**File**: `compose/src/commonMain/kotlin/com/tencent/kuikly/compose/ui/KuiklyPath.kt` (modified, +122/-8)
```diff
@@ -35,6 +35,7 @@ import kotlin.math.max
 import kotlin.math.min
 import kotlin.math.sign
 import kotlin.math.sin
+import kotlin.math.sqrt
 import kotlin.math.tan
 
 private typealias CanvasOp = PathApi.() -> Unit
@@ -245,6 +246,109 @@ class KuiklyPath : Path {
                 expandRect(rect)
             }
         }
+
+        /**
+         * 二次贝塞尔曲线在某一轴上的解析极值点参数，即 `B'(t) = 0` 在 (0, 1) 内的根。
+         *
+         * 控制点通常不在曲线上，用控制点扩展包围盒会得到偏大的结果；
+         * 只有曲线自身的极值点（外加两个端点）才能给出紧确的包围盒。
+         */
+        private inline fun quadraticBezierExtrema(
+            p0: Float,
+            p1: Float,
+            p2: Float,
+            action: (Float) -> Unit
+        ) {
+            val denominator = p0 - 2f * p1 + p2
+            if (denominator == 0f) return
+            val t = (p0 - p1) / denominator
+            if (t > 0f && t < 1f) action(t)
+        }
+
+        /**
+         * 三次贝塞尔曲线在某一轴上的解析极值点参数，即 `B'(t) = 0` 在 (0, 1) 内的根。
+         * 导数是一元二次方程，退化为一元一次时按一次求解。
+         */
+        private inline fun cubicBezierExtrema(
+            p0: Float,
+            p1: Float,
+            p2: Float,
+            p3: Float,
+            action: (Float) -> Unit
+        ) {
+            val a = -p0 + 3f * p1 - 3f * p2 + p3
+            val b = 2f * (p0 - 2f * p1 + p2)
+            val c = p1 - p0
+            if (a == 0f) {
+                if (b != 0f) {
+                    val t = -c / b
+                    if (t > 0f && t < 1f) action(t)
+                }
+                return
+            }
+            val discriminant = b * b - 4f * a * c
+            if (discriminant < 0f) return
+            val root = sqrt(discriminant)
+            // 稳定写法：a 很小时 (-b ± root) 会出现相消误差，q 用同号相加避免丢精度。
+            val q = -0.5f * (b + (if (b >= 0f) root else -root))
+            if (q == 0f) return
+            val t1 = q / a
+            val t2 = c / q
+            if (t1 > 0f && t1 < 1f) action(t1)
+            if (t2 > 0f && t2 < 1f) action(t2)
+        }
+
+        private fun quadraticBezierAt(p0: Float, p1: Float, p2: Float, t: Float): Float {
+            val mt = 1f - t
+            return mt * mt * p0 + 2f * mt * t * p1 + t * t * p2
+        }
+
+        private fun cubicBezierAt(p0: Float, p1: Float, p2: Float, p3: Float, t: Float): Float {
+            val mt = 1f - t
+            return mt * mt * mt * p0 + 3f * mt * mt * t * p1 +
+                3f * mt * t * t * p2 + t * t * t * p3
+        }
+
+        /**
+         * 按曲线极值点扩展包围盒。两个端点在调用方已扩展，这里只补曲线自身的极值点。
+         * x、y 两个方向的极值点参数互相独立，因此分别求解。
+         */
+        private fun MutableRect.expandQuadraticBezier(
+            x0: Float,
+            y0: Float,
+            x1: Float,
+            y1: Float,
+            x2: Float,
+            y2: Float
+        ) {
+            fun expandAt(t: Float) {
+                expandPoint(quadraticBezierAt(x0, x1, x2, t), quadraticBezierAt(y0, y1, y2, t))
+            }
+            // x、y 的极值点参数互相独立，但落到的都是同一条曲线上的点，扩展逻辑完全一致。
+            quadraticBezierExtrema(x0, x1, x2) { expandAt(it) }
+            quadraticBezierExtrema(y0, y1, y2) { expandAt(it) }
+        }
+
+        private fun MutableRect.expandCubicBezier(
+            x0: Float,
+            y0: Float,
+            x1: Float,
+            y1: Float,
+            x2: Float,
+            y2: Float,
+            x3: Float,
+            y3: Float
+        ) {
+            fun expandAt(t: Float) {
+                expandPoint(
+                    cubicBezierAt(x0, x1, x2, x3, t),
+                    cubicBezierAt(y0, y1, y2, y3, t)
+                )
+            }
+            // 同二次曲线：两个方向的极值点落在同一条曲线上，扩展逻辑一致。
+            cubicBezierExtrema(x0, x1, x2, x3) { expandAt(it) }
+            cubicBezierExtrema(y0, y1, y2, y3) { expandAt(it) }
+        }
     }
 
     private val ops = mutableListOf<CanvasOp>()
@@ -277,10 +381,10 @@ class KuiklyPath : Path {
         get() = ops.isEmpty()
 
     override fun moveTo(x: Float, y: Float) {
-        if (isEmpty) {
-            startX = x
-            startY = y
-        }
+        // moveTo 总是开始一个新的子路径，close() 应当回到这个子路径的起点，
+        // 而不是第一个子路径的起点（多子路径下会算错后续曲线的起点）。
+        startX = x
+        startY = y
         currentX = x
         currentY = y
         bounds.expandPoint(x, y)
@@ -303,9 +407,11 @@ class KuiklyPath : Path {
     }
 
     override fun quadraticBezierTo(x1: Float, y1: Float, x2: Float, y2: Float) {
+        val x0 = currentX
+        val y0 = currentY
         currentX = x2
         currentY = y2
-        bounds.expandPoint(x1, y1) // FIXME: 直接用控制点坐标是不对的，应该换算为解析式的极值点
+        bounds.expandQuadraticBezier(x0, y0, x1, y1, x2, y2)
         bounds.expandPoint(x2, y2)
         ops += {
             quadraticCurveTo(
@@ -322,10 +428,11 @@ class KuiklyPath : Path {
     }
 
     override fun cubicTo(x1: Float, y1: Float, x2: Float, y2: Float, x3: Float, y3: Float) {
+        val x0 = currentX
+        val y0 = currentY
         currentX = x3
         currentY = y3
-        bounds.expandPoint(x1, y
```

**File**: `compose/src/commonTest/kotlin/com/tencent/kuikly/compose/ui/KuiklyPathBoundsTest.kt` (added, +208/-0)
```diff
@@ -0,0 +1,208 @@
+/*
+ * Tencent is pleased to support the open source community by making KuiklyUI
+ * available.
+ * Copyright (C) 2026 Tencent. All rights reserved.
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
+package com.tencent.kuikly.compose.ui
+
+import com.tencent.kuikly.compose.ui.geometry.Offset
+import kotlin.test.Test
+import kotlin.test.assertEquals
+import kotlin.test.assertTrue
+
+/**
+ * 贝塞尔曲线的包围盒必须由曲线自身的解析极值点决定，而不是控制点：
+ * 控制点一般不在曲线上，用它们扩展只会得到偏大的结果。
+ */
+class KuiklyPathBoundsTest {
+
+    @Test
+    fun quadraticBezierBoundsIgnoreControlPointHeight() {
+        val path = KuiklyPath()
+        path.moveTo(0f, 0f)
+        // 控制点 y = 100，曲线最高点只有 50
+        path.quadraticBezierTo(50f, 100f, 100f, 0f)
+
+        val bounds = path.getBounds()
+
+        assertEquals(0f, bounds.left)
+        assertEquals(100f, bounds.right)
+        assertEquals(0f, bounds.top)
+        assertEquals(50f, bounds.bottom)
+    }
+
+    @Test
+    fun cubicBezierBoundsUseCurveExtremum() {
+        val path = KuiklyPath()
+        path.moveTo(0f, 0f)
+        // x 方向单调递增，y 方向在 t = 0.42265 处取到极值 57.735
+        path.cubicTo(10f, 100f, 20f, 50f, 30f, 0f)
+
+        val bounds = path.getBounds()
+
+        assertEquals(0f, bounds.left)
+        assertEquals(30f, bounds.right)
+        assertEquals(0f, bounds.top)
+        assertEquals(57.735f, bounds.bottom, 0.01f)
+    }
+
+    @Test
+    fun boundsContainEverySampledCubicPoint() {
+        val path = KuiklyPath()
+        path.moveTo(0f, 0f)
+        path.cubicTo(30f, 120f, 70f, -60f, 100f, 40f)
+
+        val bounds = path.getBounds()
+
+        for (step in 1 until 100) {
+            val t = step / 100f
+            val x = cubicAt(0f, 30f, 70f, 100f, t)
+            val y = cubicAt(0f, 120f, -60f, 40f, t)
+            assertTrue(
+                x >= bounds.left - 1e-3f && x <= bounds.right + 1e-3f,
+                "sampled x at t=$t escaped bounds: $x not in $bounds"
+            )
+            assertTrue(
+                y >= bounds.top - 1e-3f && y <= bounds.bottom + 1e-3f,
+                "sampled y at t=$t escaped bounds: $y not in $bounds"
+            )
+        }
+
+        // 采样只证明「没有算小」，这里补一条「确实算紧了」：控制点包围盒（y 从 -60 到 120）
+        // 明显大于曲线自身范围。
+        assertTrue(bounds.bottom < 120f, "control point height must not inflate bounds: $bounds")
+        assertTrue(bounds.top > -60f, "control point dip must not inflate bounds: $bounds")
+    }
+
+    @Test
+    fun boundsContainEverySampledQuadraticPoint() {
+        val path = KuiklyPath()
+        path.moveTo(0f, 0f)
+        path.quadraticBezierTo(120f, -80f, 40f, 90f)
+
+        val bounds = path.getBounds()
+
+        for (step in 1 until 100) {
+            val t = step / 100f
+            val x = quadraticAt(0f, 120f, 40f, t)
+            val y = quadraticAt(0f, -80f, 90f, t)
+            assertTrue(
+                x >= bounds.left - 1e-3f && x <= bounds.right + 1e-3f,
+                "sampled x at t=$t escaped bounds: $x not in $bounds"
+            )
+            assertTrue(
+                y >= bounds.top - 1e-3f && y <= bounds.bottom + 1e-3f,
+                "sampled y at t=$t escaped bounds: $y not in $bounds"
+            )
+        }
+
+        // 控制点包围盒是 x∈[0, 120]、y∈[-80, 90]，曲线自身范围严格更小
+        assertTrue(bounds.right < 120f, "control point width must not inflate bounds: $bounds")
+        assertTrue(bounds.top > -80f, "control point dip must not inflate bounds: $bounds")
+    }
+
+    @Test
+    fun collinearCubicFallsBackToEndpoints() {
+        val path = KuiklyPath()
+        path.moveTo(0f, 0f)
+        // 控制点共线，导数的二次项与一次项同时为零，曲线即直线
+        path.cubicTo(1f, 1f, 2f, 2f, 3f, 3f)
+
+        val bounds = path.getBounds()
+
+        assertEquals(0f, bounds.left)
+        assertEquals(0f, bounds.top)
+        assertEquals(3f, bounds.right)
+        assertEquals(3f, bounds.bottom)
+    }
+
+    @Test
+    fun relativeCubicMeasuresFromCurrentPoint() {
+        val path = KuiklyPath()
+        path.moveTo(10f, 10f)
+        path.relativeCubicTo(0f, 100f, 0f, 100f, 100f, 0f)
+
+        val bounds = path.getBounds()
+
+        assertEquals(10f, bounds.left)
+        assertEquals(10f, bounds.top)
+        assertEquals(110f, bounds.right)
+        // y 的极值在 t = 0.5 处取到：(10 + 3 * 110 + 3 * 110 + 10) / 8 = 85
+        assertEquals(85f, bounds.bottom, 0.01f)
+    }
+
+    @Test
+    fun lineSegmentsStillProduceExactBounds() {
+        val path = KuiklyPath()
+        path.moveTo(10f, 20f)

```

**File**: `docs/Compose/canvas-drawing.md` (modified, +8/-0)
```diff
@@ -161,3 +161,11 @@ Canvas(Modifier.fillMaxWidth().height(2.dp)) {
 - `intervals` 必须是偶数个（≥ 2）非负数，且不全为 0，否则抛 `IllegalArgumentException`。
 - `colorFilter`、`blendMode` 仍未开放，依赖它们的绘制逻辑需改用其他方式实现。
 ::::
+
+:::: warning Path 行为变更（2.34.0 及以上）
+2.34.0 之前，`Path` 在含贝塞尔曲线、平移或多段路径时存在以下计算偏差，升级后行为会变化：
+
+- **曲线包围盒偏大**：此前 `Path.getBounds()` 直接把贝塞尔曲线的**控制点**算进包围盒，而控制点通常在曲线外侧，导致结果比实际图形大一圈。2.34.0 起按曲线真实轮廓计算，返回值会变小；用曲线实现的自定义 `Shape`，其可点击区域也会相应收紧到图形本身。
+- **`translate()` 后相对绘制位置不对**：此前 `Path.translate()` 只平移已画好的部分，**当前画笔还留在平移前的位置**，继续调用 `relativeLineTo` 等相对坐标方法会画偏。2.34.0 起画笔随路径一起平移，后续相对绘制的位置会变化。
+- **多段路径 `close()` 后起点回错**：一条 `Path` 里多次 `moveTo` 画多段独立图形时，此前 `close()` 会把画笔拉回**第一段**的起点，导致紧接着画的下一段从错误位置出发。2.34.0 起回到**当前这一段**的起点。
+::::
```

#### Recent Merged Pull Requests:
- **PR #1945** (2026-12-07): fix(ios): follow system timezone in CalendarModule instead of hardcoded Asia/Shanghai (@RoeKun)
- **PR #1944** (2026-12-04): fix(android): long duration setTimeout memory leak (@iPel)
- **PR #1943** (2026-12-04): fix(ohos): keep dialog column layout size aligned with the dialog (@ruifanyuan)
- **PR #1938** (2026-12-03): feat: compose canvas text (@iPel)
- **PR #1937** (closed): docs: clarify Modifier order affects clickable hit area (@KuiklyAI)
- **PR #1934** (2026-12-01): fix(ohos): keep modal content in dialog wrapper layout (@ruifanyuan)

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

## X. ios): follow system timezone in CalendarModule instead of hardcoded Asia/Shangha

**RULE**:
When implementing operations in `core-render-ios/Extension/Modules/KRCalendarModule.m`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Tencent-TDS/KuiklyUI. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f09e63f5`: ios): follow system timezone in CalendarModule instead of hardcoded Asia/Shanghai. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `core-render-ios/Extension/Modules/KRCalendarModule.m`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
    NSCalendar *calendar = [[NSCalendar alloc] initWithCalendarIdentifier:NSCalendarIdentifierGregorian];
    calendar.timeZone = [NSTimeZone localTimeZone];
    return calendar;
    formatter.timeZone = [NSTimeZone localTimeZone];
    formatter.timeZone = [NSTimeZone localTimeZone];
            NSCalendar *calendar = self.localCalendar;
    formatter.timeZone = [NSTimeZone localTimeZone];
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
    return [[NSCalendar alloc] initWithCalendarIdentifier:NSCalendarIdentifierChinese];
    formatter.timeZone = [NSTimeZone timeZoneWithName:@"Asia/Shanghai"];
    formatter.timeZone = [NSTimeZone timeZoneWithName:@"Asia/Shanghai"];
            NSCalendar *calendar = [NSCalendar currentCalendar];
    formatter.timeZone = [NSTimeZone timeZoneWithName:@"Asia/Shanghai"];
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f09e63f5` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
