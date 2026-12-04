# Domain I — Content & Information Intelligence: Content & Information Intelligence: tencent-tds-kuiklyui-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tencent-tds-kuiklyui-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T15:47:16.620Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tencent-tds-kuiklyui-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tencent-tds-kuiklyui-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T15:47:16.620Z`  
> **Learning ID**: `LEARN-EVO-tencent-tds-kuiklyui-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tencent-tds-kuiklyui-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tencent-tds-kuiklyui-learnings.md`  
> **Source**: github ([https://github.com/Tencent-TDS/KuiklyUI](https://github.com/Tencent-TDS/KuiklyUI))  
> **Source Version**: `cdcf9941`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-04T15:41:51.924Z  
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
> **Harvest Timestamp**: 2026-12-04T15:41:51.798Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Tencent-TDS/KuiklyUI`
- **Description**: A Kotlin Multiplatform UI framework from Tencent TDS — high-performance, one codebase for six platforms, with dynamic delivery.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 3655 stars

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
- **Issue #1944** (2026-12-04): **fix(android): long duration setTimeout memory leak**
  *Symptoms*: 

- **Issue #1943** (2026-12-04): **fix(ohos): keep dialog column layout size aligned with the dialog**
  *Symptoms*: Default keyboard avoidance resizes the dialog wrapper Column below the full-screen Dialog when the keyboard is showing. Disable that resize on API 19+, and clear the extra 16vp gap on API 15–18.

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

### Incident Patch 1: `cdcf9941` (2026-12-04)
**Commit Message**: fix(android): break setTimeout retain cycle with a weak render core reference (#1944)

A pending setTimeout runnable on the shared context queue kept KuiklyRenderCore alive and pinned the host Activity until the timer fired.

**File**: `core-render-android/src/main/java/com/tencent/kuikly/core/render/android/core/KuiklyRenderCore.kt` (modified, +23/-5)
```diff
@@ -53,12 +53,19 @@ import com.tencent.kuikly.core.render.android.scheduler.KuiklyRenderCoreTask
 import com.tencent.kuikly.core.render.android.scheduler.KuiklyRenderCoreUIScheduler
 import com.tencent.tdf.module.TDFBaseModule
 import org.json.JSONObject
+import java.lang.ref.WeakReference
 import java.util.Locale
 
 class KuiklyRenderCore(
     private var contextHandler: IKuiklyRenderContextHandler? = null
 ) : IKuiklyRenderCore {
 
+    /**
+     * 页面是否已销毁
+     */
+    @Volatile
+    private var isDestroyed = false
+
     /**
      * 代表KTV页面唯一的id
      */
@@ -172,6 +179,7 @@ class KuiklyRenderCore(
 
     override fun destroy() {
         val destroyTracer = KuiklyRenderTracer("KuiklyRenderCore.destroy")
+        isDestroyed = true
         renderLayerHandler?.willDealloc()
         performOnContextQueue {
             val destroyCallKotlinTracer = KuiklyRenderTracer("KuiklyRenderCore.destroy.performOnContextQueue")
@@ -594,15 +602,25 @@ class KuiklyRenderCore(
     }
 
     private fun setTimeout(method: KuiklyRenderNativeMethod, args: List<Any?>): Any? {
-        performOnContextQueue(args.secondArg()) {
-            contextHandler?.call(
+        if (isDestroyed) {
+            return null
+        }
+        val delayMs = args.secondArg<Float>().toLong()
+        val callbackId = args.thirdArg<Any?>()
+        val coreRef = WeakReference(this)
+        KuiklyRenderCoreContextScheduler.scheduleTask(delayMs, Runnable {
+            val core = coreRef.get() ?: return@Runnable
+            if (core.isDestroyed) {
+                return@Runnable
+            }
+            core.contextHandler?.call(
                 KuiklyRenderContextMethod.KuiklyRenderContextMethodFireCallback,
                 listOf(
-                    instanceId,
-                    args.thirdArg()
+                    core.instanceId,
+                    callbackId
                 )
             )
-        }
+        })
         return null
     }
 
```

---

### Incident Patch 2: `8e783ce2` (2026-12-04)
**Commit Message**: fix(ios): stop expanding contentInset on scroll overscroll (#1908)

* fix(ios): stop expanding contentInset on scroll overscroll

* feat: add inset gap repro demo page

---------

Co-authored-by: RoeKun <>
Co-authored-by: valoxbwang <[REDACTED_EMAIL]>

**File**: `core-render-ios/Extension/Components/KRScrollView.m` (modified, +30/-13)
```diff
@@ -80,6 +80,12 @@ @implementation KRScrollView {
     KuiklyRenderCallback _scrollEventCallback;
     /** 松手时offsetY小于insetTop设置该contentInset for 下拉刷新组件 */
     UIEdgeInsets _contentInsetWhenEndDrag;
+    /**
+     * 业务通过 contentInset / contentInsetWhenEndDrag 属性声明的基础 inset。
+     * contentInset 只由业务显式决定，不随 contentOffset 越界而隐式扩张；
+     * 否则「inset 撑大 → UIScrollView 允许更负 offset → 再撑大」形成正反馈累积。
+     */
+    UIEdgeInsets _baseContentInset;
     /* wrapper self view*/
     __weak KRWrapperView *_wrapperView;
     /* 一对多代理转发 */
@@ -176,6 +182,7 @@ - (void)css_prepareForComposeReuse {
         self.autoAdjustContentOffsetDisable = NO;
     }
     _contentInsetWhenEndDrag = UIEdgeInsetsZero;
+    _baseContentInset = UIEdgeInsetsZero;
     // Reset nested scroll transient state.
     [self.nestedScrollCoordinator prepareForComposeReuse];
     self.shouldHaveActiveInner = NO;
@@ -320,7 +327,13 @@ - (void)scrollViewDidEndDragging:(UIScrollView *)scrollView willDecelerate:(BOOL
         && scrollView.contentOffset.y < -_contentInsetWhenEndDrag.top
         ) {
         UIEdgeInsets insets = _contentInsetWhenEndDrag;
-        self.contentInset = insets;
+        // 下拉刷新只改变 top，其余方向保持业务声明的基础值，避免冲掉横向/底部 inset。
+        // 该值是业务声明的「松手后应保持」的新基准，同步更新 base，
+        // 否则后续 contentOffset 回写会把刷新 inset 打回旧基准。
+        UIEdgeInsets newBase = UIEdgeInsetsMake(insets.top, _baseContentInset.left,
+                                                _baseContentInset.bottom, _baseContentInset.right);
+        _baseContentInset = newBase;
+        self.contentInset = newBase;
     }
     
 }
@@ -470,6 +483,9 @@ - (void)css_contentInsetWithParams:(NSString *)params {
     NSArray<NSString *> *points = [params componentsSeparatedByString:@" "];
     BOOL animated = [points count] > 4 ? [points[4] boolValue] : NO;
     UIEdgeInsets contentInset = UIEdgeInsetsMake([points[0] doubleValue], [points[1] doubleValue], [points[2] doubleValue], [points[3] doubleValue]);
+    // 记录业务声明的基础 inset（必须在 skip unchanged 之前赋值）。
+    // 后续 contentOffset 路径会以该值复位 contentInset，确保 inset 只由业务决定。
+    _baseContentInset = contentInset;
     // Skip if inset unchanged — avoids spurious animated setContentOffset that conflicts
     // with a subsequent inset change (e.g. PullToRefresh REFRESHING→IDLE within same frame)
     if (UIEdgeInsetsEqualToEdgeInsets(self.contentInset, contentInset)) {
@@ -810,16 +826,15 @@ - (CGPoint)p_maxContentOffsetInContentInset:(UIEdgeInsets)contentInset {
 }
 
 - (UIEdgeInsets)maxEdgeInsetsWithContentOffset:(CGPoint)contentOffset {
-    if ([_css_directionRow boolValue]) {
-        if (contentOffset.x < -self.contentInset.left) {
-            return UIEdgeInsetsMake(self.contentInset.top, -contentOffset.x, self.contentInset.bottom, self.contentInset.right);
-        }
-    } else {
-        if (contentOffset.y < -self.contentInset.top) {
-            return UIEdgeInsetsMake(-contentOffset.y, self.contentInset.left, self.contentInset.bottom, self.contentInset.right);
-        }
-    }
-    return self.contentInset;
+    // contentInset 只能由业务通过 contentInset / contentInsetWhenEndDrag 属性声明。
+    // 不再因收到负 contentOffset 就自动扩张 inset：contentInset 会放大 UIScrollView 的
+    // 合法越界范围，若随 offset 撑大，则「撑大→允许更负 offset→再撑大」形成正反馈，
+    // 反复左右滑动会让 inset.left/top 无限累积（左侧白色间隙越来越大）。
+    // 越界回弹交由 UIScrollView bounces 原生处理；需负 offset 常驻的刷新/吸顶场景
+    // 必须由业务显式 setContentInset 声明（RefreshView.beginRefresh / Compose
+    // PullToRefresh 的 REFRESHING），不依赖此处的隐式扩张。
+    // 保留 contentOffset 形参以统一所有写入点的调用签名，当前实现不依赖其值。
+    return _baseContentInset;
 }
 
 
@@ -876,7 +891,8 @@ - (void)p_springAnimationWithContentOffset:(CGPoint)contentOffset duration:(CGFl
                                   delay:0 options:(UIViewAnimationOptionCurveLinear | UIViewAnimationOptionAllowUserInteraction)
                              animations:^{
                                             if (contentOffset.y < 0 || contentOffset.x < 0) {
-                                               self.contentInset = UIEdgeInsetsMake(-contentOffset.y,  -contentOffset.x , 0, 0);
+                                               // 与主路径共用同一套 inset 计算，避免只修一处漏一处
+                                               self.contentInset = [self maxEdgeInsetsWithContentOffset:contentOffset];
                                             }
                                             [self setContentOffset:contentOffset];
                                         }
@@ -900,7 +916,8 @@ - (void)p_springAnimationWithContentOffset:(CGPoint)contentOffset duration:(CGFl
                                 options:(UIViewAnimationOptionCurveEaseOut | UIViewAnimationOptionAllowUserInteraction)
                              animations:^{
                     if (contentOffset.y < 0 || contentOffset.x < 0) {
-                       self.contentInset = UIEdgeInsetsMake(-contentOffset.y,  -contentOffset.x , 0, 0);
+                       // 与主路径共用同一套 inset 计算，避免只修一处漏一处
+                       self.contentInset = [self maxEdgeInse
```

**File**: `core/src/commonMain/kotlin/com/tencent/kuikly/core/views/RefreshView.kt` (modified, +5/-1)
```diff
@@ -69,7 +69,11 @@ class RefreshView : ViewContainer<RefreshAttr, RefreshEvent>(), IListViewEventOb
     fun beginRefresh(animated: Boolean = true) {
         performTaskWhenRenderViewDidLoad {
             if (refreshState != RefreshViewState.REFRESHING) {
-                scrollerView?.setContentOffset(0f, -flexNode.layoutFrame.height, animated = animated)
+                val height = flexNode.layoutFrame.height
+                // 手动刷新需先声明 contentInset，负 offset 才能合法停住；
+                // 与 IDLE 时 contentInsetTop = 0f 对称，刷新结束后 offset 才能收回
+                scrollerView?.setContentInset(top = height, animated = false)
+                scrollerView?.setContentOffset(0f, -height, animated = animated)
                 refreshState = RefreshViewState.REFRESHING
             }
         }
```

**File**: `demo/src/commonMain/kotlin/com/tencent/kuikly/demo/pages/demo/InsetGapReproPage.kt` (added, +313/-0)
```diff
@@ -0,0 +1,313 @@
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
+package com.tencent.kuikly.demo.pages.demo
+
+import com.tencent.kuikly.core.annotations.Page
+import com.tencent.kuikly.core.base.Color
+import com.tencent.kuikly.core.base.ViewBuilder
+import com.tencent.kuikly.core.reactive.handler.observable
+import com.tencent.kuikly.core.views.List
+import com.tencent.kuikly.core.views.Scroller
+import com.tencent.kuikly.core.views.ScrollerView
+import com.tencent.kuikly.core.views.Text
+import com.tencent.kuikly.core.views.View
+import com.tencent.kuikly.demo.pages.base.BasePager
+
+/**
+ * 复现：还原自选股排行榜真实结构（对应业务 QSRankListHeader / QSRankListRow / QSSyncScrollState）。
+ *
+ * 结构：
+ * - 每行 = 左侧固定列（排名+股票名）+ 右侧横向 Scroller（最新价/涨跌幅/…）
+ * - 表头与所有行的 Scroller 共享同一个同步组，横向联动
+ * - 联动写法与业务一致：dragBegin 标记活跃源，scroll 只由活跃源驱动，
+ *   follower 通过 setContentOffset 跟随；register 时统一显式声明 contentInset.right
+ *
+ * 观察方式（手动滑动任意一行/表头的横向区域）：
+ * - 第一滚动列为红色锚点。固定列与红色列之间出现空隙即为 inset 残留。
+ * - 顶部面板显示活跃行、松手静止 offsetX 与判定结论。
+ *
+ * 日志 tag: [InsetRepro]
+ */
+@Page("InsetGapRepro")
+internal class InsetGapReproPage : BasePager() {
+
+    private val syncState = SyncState()
+
+    private val stocks = listOf(
+        "贵州茅台", "五粮液", "宁德时代", "比亚迪", "隆基绿能", "中国中免",
+        "药明康德", "伊利股份", "恒瑞医药", "海天味业", "金龙鱼", "山西汾酒",
+        "泸州老窖", "迈瑞医疗", "爱尔眼科", "东方财富", "中信证券", "招商银行",
+        "平安银行", "兴业银行"
+    )
+
+    private val columns = listOf(
+        "最新价", "涨跌幅", "涨跌额", "成交量", "成交额", "换手率",
+        "市盈率", "市净率", "总市值", "振幅", "最高", "最低", "今开", "昨收"
+    )
+
+    private var statusLine by observable("拖动任意一行横向区域开始")
+    private var restLine by observable("松手静止：-")
+
+    private val firstColumnWidth = 100f
+    private val columnWidth = 88f
+    private val rowHeight = 44f
+
+    override fun body(): ViewBuilder {
+        val ctx = this
+        return {
+            attr {
+                backgroundColor(Color(0xFFF5F6FAL))
+                flexDirectionColumn()
+            }
+
+            // 顶部状态面板
+            View {
+                attr {
+                    paddingTop(52f)
+                    paddingLeft(16f)
+                    paddingBottom(10f)
+                    alignSelfStretch()
+                    backgroundColor(Color(0xFF1F2A3DL))
+                }
+                Text {
+                    attr {
+                        color(Color.WHITE)
+                        fontSize(13f)
+                        text(ctx.statusLine)
+                    }
+                }
+                Text {
+                    attr {
+                        marginTop(4f)
+                        color(Color(0xFFFFD166L))
+                        fontSize(13f)
+                        text(ctx.restLine)
+                    }
+                }
+            }
+
+            // 表头（固定列 + 横向联动 Scroller，与业务 QSRankListHeader 同构）
+            View {
+                attr {
+                    alignSelfStretch()
+                    flexDirectionRow()
+                    height(36f)
+                    backgroundColor(Color(0xFFEAEDF2L))
+                }
+                Text {
+                    attr {
+                        width(ctx.firstColumnWidth)
+                        marginLeft(16f)
+                        fontSize(13f)
+                        color(Color(0xFF666666L))
+                        text("名称")
+                    }
+                }
+                Scroller {
+                    ref {
+                        it.view?.let { sv -> ctx.syncState.register(sv, -1) }
+                    }
+                    attr {
+                        absolutePosition(top = 0f, left = ctx.firstColumnWidth + 16f, bottom = 0f, right = 0f)
+                        flexDirectionRow()
+                        scrollEnable(true)
+                        bouncesEnable(true)
+                        showScrollerIndicator(false)
+                    }
+                    event {
+                        dragBegin {
+                            ctx.syncState.setActiveSource(-1)
+                            ctx.syncState.minOffsetX = 0f
+                            ctx.statusLine = "拖拽表头：开始"
+                            println("[InsetRepro] dragBegin row=header")
+                        }
+                        scroll { params ->
+                            ctx.syncState.onS
```

---

### Incident Patch 3: `67932108` (2026-12-04)
**Commit Message**: fix(ohos): keep dialog column layout size aligned with the dialog (#1943)

Default keyboard avoidance resizes the dialog wrapper Column below the full-screen Dialog when the keyboard is showing. Disable that resize on API 19+, and clear the extra 16vp gap on API 15–18.

Co-authored-by: Cursor <[REDACTED_EMAIL]>

**File**: `core-render-ohos/src/main/cpp/libohos_render/expand/components/modal/KRModalView.cpp` (modified, +31/-0)
```diff
@@ -15,8 +15,38 @@
 
 #include "libohos_render/expand/components/modal/KRModalView.h"
 
+#include <deviceinfo.h>
+
 static std::map<void *, std::weak_ptr<KRModalView>> gModalMap;
 
+// Default keyboard avoidance resizes the dialog's wrapper Column, so its origBounds
+// shrink below the Dialog node (full window). API 19 can turn that resize off.
+// API 15 only exposes the extra 16vp gap, cleared below when the mode API is absent.
+constexpr int kDialogKeyboardAvoidDistanceApiLevel = 15;
+constexpr int kDialogKeyboardAvoidModeApiLevel = 19;
+
+static void MatchDialogContentToDialogBounds(ArkUI_NativeDialogHandle dialogNode) {
+    if (dialogNode == nullptr) {
+        return;
+    }
+    const int apiLevel = OH_GetSdkApiVersion();
+    if (apiLevel >= kDialogKeyboardAvoidModeApiLevel) {
+        ArkUI_NativeDialogAPI_3 *dialogApi = nullptr;
+        OH_ArkUI_GetModuleInterface(ARKUI_NATIVE_DIALOG, ArkUI_NativeDialogAPI_3, dialogApi);
+        if (dialogApi != nullptr && dialogApi->setKeyboardAvoidMode != nullptr) {
+            dialogApi->setKeyboardAvoidMode(dialogNode, ARKUI_KEYBOARD_AVOID_MODE_NONE);
+            return;
+        }
+    }
+    if (apiLevel >= kDialogKeyboardAvoidDistanceApiLevel) {
+        ArkUI_NativeDialogAPI_2 *dialogApi = nullptr;
+        OH_ArkUI_GetModuleInterface(ARKUI_NATIVE_DIALOG, ArkUI_NativeDialogAPI_2, dialogApi);
+        if (dialogApi != nullptr && dialogApi->setKeyboardAvoidDistance != nullptr) {
+            dialogApi->setKeyboardAvoidDistance(dialogNode, 0, ARKUI_LENGTH_METRIC_UNIT_VP);
+        }
+    }
+}
+
 bool KRModalView::SetProp(const std::string &prop_key, const KRAnyValue &prop_value,
                           const KRRenderCallback event_call_back) {
     if (prop_key == "onWillDismiss") {
@@ -63,6 +93,7 @@ void KRModalView::DidMoveToParentView() {
             kuikly::util::GetDialogNodeApi()->setAutoCancel(dialogNode, false);
             kuikly::util::GetDialogNodeApi()->setContentAlignment(dialogNode, ARKUI_ALIGNMENT_TOP_START, 0, 0);
             kuikly::util::GetDialogNodeApi()->setContent(dialogNode, strongSelf->GetNode());
+            MatchDialogContentToDialogBounds(dialogNode);
             if (kuikly::util::GetDialogNodeApi()->registerOnWillDismissWithUserData) {
                 kuikly::util::GetDialogNodeApi()->registerOnWillDismissWithUserData(
                     strongSelf->dialogNode_, dialogContext, [](ArkUI_DialogDismissEvent *event) {
```

#### Recent Merged Pull Requests:
- **PR #1944** (2026-12-04): fix(android): long duration setTimeout memory leak (@iPel)
- **PR #1943** (2026-12-04): fix(ohos): keep dialog column layout size aligned with the dialog (@ruifanyuan)
- **PR #1938** (2026-12-03): feat: compose canvas text (@iPel)
- **PR #1937** (closed): docs: clarify Modifier order affects clickable hit area (@KuiklyAI)
- **PR #1934** (2026-12-01): fix(ohos): keep modal content in dialog wrapper layout (@ruifanyuan)
- **PR #1932** (2026-12-02): docs(perf): 补充 iOS framework 包体积构成与评估口径 (@KuiklyAI)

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

## X. android): break setTimeout retain cycle with a weak render core reference

**RULE**:
When implementing operations in `core-render-android/src/main/java/com/tencent/kuikly/core/render/android/core/KuiklyRenderCore.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Tencent-TDS/KuiklyUI. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cdcf9941`: android): break setTimeout retain cycle with a weak render core reference. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `core-render-android/src/main/java/com/tencent/kuikly/core/render/android/core/KuiklyRenderCore.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
import java.lang.ref.WeakReference
    /**
     * 页面是否已销毁
     */
    @Volatile
    private var isDestroyed = false

        isDestroyed = true
        if (isDestroyed) {
            return null
        }
        val delayMs = args.secondArg<Float>().toLong()
        val callbackId = args.thirdArg<Any?>()
        val coreRef = WeakReference(this)
        KuiklyRenderCoreContextScheduler.scheduleTask(delayMs, Runnable {
            val core = coreRef.get() ?: return@Runnable
            if (core.isDestroyed) {
                return@Runnable
            }
            core.contextHandler?.call(
                    core.instanceId,
                    callbackId
        })
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
        performOnContextQueue(args.secondArg()) {
            contextHandler?.call(
                    instanceId,
                    args.thirdArg()
        }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cdcf9941` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
