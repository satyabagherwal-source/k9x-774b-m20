# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: gitliveapp-firebase-kotlin-sdk-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "gitliveapp-firebase-kotlin-sdk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T11:17:28.899Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gitliveapp-firebase-kotlin-sdk-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gitliveapp-firebase-kotlin-sdk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T11:17:28.899Z`  
> **Learning ID**: `LEARN-EVO-gitliveapp-firebase-kotlin-sdk-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from gitliveapp-firebase-kotlin-sdk-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/gitliveapp-firebase-kotlin-sdk-learnings.md`  
> **Source**: github ([https://github.com/GitLiveApp/firebase-kotlin-sdk](https://github.com/GitLiveApp/firebase-kotlin-sdk))  
> **Source Version**: `08ffcf26`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T11:16:25.699Z  
> **Learning ID**: `learn-github-gitliveapp-firebase-kotlin-sdk`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): GitLiveApp/firebase-kotlin-sdk

> **Canonical Artifact**: `07_PROJECT_LEARNING/gitliveapp-firebase-kotlin-sdk-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/GitLiveApp/firebase-kotlin-sdk](https://github.com/GitLiveApp/firebase-kotlin-sdk))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-25T11:16:25.690Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GitLiveApp/firebase-kotlin-sdk`
- **Description**: Firebase Kotlin Multiplatform SDK
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1752 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `firebase-app/src/commonMain/kotlin/java/util/Date.kt`
```
/*
 * Copyright (c) 2026 GitLive Ltd.  Use of this source code is governed by the Apache 2.0 license.
 */

package java.util

import dev.gitlive.firebase.DATE_JVM_ONLY

/**
 * Stands in for `java.util.Date` so that the Firebase Android SDK members taking or returning one (`Timestamp(Date)`,
 * `Timestamp.toDate()`) can be declared in common code and deprecated with an error naming their `kotlin.time.Instant`
 * counterparts. A value of this type cannot exist in common code: the class has no members and cannot be constructed.
 * On Android and the JVM the class is a header stub that is stripped from the output (see buildSrc utils/HeaderStubs.kt),
 * so code there uses the JDK's.
 */
@Deprecated(DATE_JVM_ONLY, level = DeprecationLevel.ERROR)
public class Date private constructor()

```

### Core Architecture Module: `firebase-app/src/commonMain/kotlin/java/util/concurrent/Executor.kt`
```
/*
 * Copyright (c) 2026 GitLive Ltd.  Use of this source code is governed by the Apache 2.0 license.
 */

package java.util.concurrent

import dev.gitlive.firebase.EXECUTOR_JVM_ONLY

/**
 * Stands in for `java.util.concurrent.Executor` so that the Firebase Android SDK members taking one (the `Executor` overloads
 * of the `Task` listeners and continuations and of `addSnapshotListener`, `SnapshotListenOptions.Builder.setExecutor`) can be
 * declared in common code and deprecated with an error naming their multiplatform counterparts. A value of this type cannot
 * exist in common code: the interface has no members and nothing implements it. On Android and the JVM the interface is a
 * header stub that is stripped from the output (see buildSrc utils/HeaderStubs.kt), so code there uses the JDK's.
 */
@Deprecated(EXECUTOR_JVM_ONLY, level = DeprecationLevel.ERROR)
public interface Executor

```

### Core Architecture Module: `firebase-app/src/commonMain/kotlin/java/util/concurrent/TimeUnit.kt`
```
/*
 * Copyright (c) 2026 GitLive Ltd.  Use of this source code is governed by the Apache 2.0 license.
 */

package java.util.concurrent

import dev.gitlive.firebase.TIME_UNIT_JVM_ONLY

/**
 * Stands in for `java.util.concurrent.TimeUnit` so that the Firebase Android SDK members taking one
 * (`HttpsCallableReference.setTimeout(Long, TimeUnit)`) can be declared in common code and deprecated with an error
 * naming their `kotlin.time.Duration` counterparts. A value of this type cannot exist in common code: the class has no
 * members and cannot be constructed. On Android and the JVM the class is a header stub that is stripped from the output
 * (see buildSrc utils/HeaderStubs.kt), so code there uses the JDK's enum.
 */
@Deprecated(TIME_UNIT_JVM_ONLY, level = DeprecationLevel.ERROR)
public class TimeUnit private constructor()

```

### Core Architecture Module: `.claude/skills/update-api-coverage/api_coverage.py`
```
#!/usr/bin/env python3
"""Recalculate the "API Coverage" badges in README.md.

Coverage for a module is the number of public, non-deprecated firebase-android-sdk
API members that this SDK's androidMain sources invoke, divided by the total
number of such members. The Android API comes from the module's api.txt on the
main branch of firebase-android-sdk, or, for the closed-source Authentication and
Analytics libraries, from `javap -v` over the AARs the Firebase BOM resolves to.

Usage (from the repository root):
    python3 .claude/skills/update-api-coverage/api_coverage.py            # print the table
    python3 .claude/skills/update-api-coverage/api_coverage.py --write    # also update README.md
    python3 .claude/skills/update-api-coverage/api_coverage.py -v         # per-class detail
    python3 .claude/skills/update-api-coverage/api_coverage.py --exclude-pipeline
    python3 .claude/skills/update-api-coverage/api_coverage.py --api-dir DIR  # use local api.txt files
    python3 .claude/skills/update-api-coverage/api_coverage.py --aar-dir DIR  # use local AAR files
"""
import argparse
import collections
import glob
import os
import re
import shutil
import subprocess
import sys
import tempfile
import urllib.request
import zipfile

ROOT = os.path.abspath(os.path.join(os.path.dirname(__file__), '..', '..', '..'))
API_URL = 'https://raw.githubusercontent.com/firebase/firebase-android-sdk/main/firebase-{}/api.txt'
MAVEN_URL = 'https://dl.google.com/dl/android/maven2/'

# Modules whose Android API is published as api.txt in firebase-android-sdk.
API_MODULES = ['database', 'firestore', 'functions', 'messaging', 'storage',
               'installations', 'config', 'perf', 'crashlytics']
# Closed-source modules: (Maven artifact holding the classes, Java package).
# The firebase-analytics AAR is an empty shim; its API lives in play-services-measurement-api,
# whose version is a dependency of the firebase-analytics POM.
AAR_MODULES = {
    'auth': ('com.google.firebase:firebase-auth', 'com.google.firebase.auth'),
    'analytics': ('com.google.android.gms:play-services-measurement-api', 'com.google.firebase.analytics'),
}
MODULES = {m: f'firebase-{m}' for m in API_MODULES + list(AAR_MODULES)}
EXCLUDED_SUBPACKAGES = ('internal', 'connector')
PIPELINE_PKGS = {'com.google.firebase.firestore.pipeline', 'com.google.firebase.firestore.pipeline.evaluation'}


def fetch_api(name, api_dir):
    if api_dir:
        return open(os.path.join(api_dir, f'{name}.txt')).read()
    with urllib.request.urlopen(API_URL.format(name)) as r:
        return r.read().decode()


def parse_api(text, exclude_pkgs=()):
    """Yield (package, class, kind, name) for every public, non-deprecated member."""
    pkg = cls = None
    cls_ok = False
    for line in text.splitlines():
        s = line.strip()
        m = re.match(r'package (\S+) \{', s)
        if m:
            pkg = m.group(1)
            continue
        m = re.match(r'((?:@\S+ )*)(public|protected) .*?(class|interface|enum|@interface) ([\w.]+)', s)
        if m and s.endswith('{'):
            cls = m.group(4)
            cls_ok = (m.group(2) == 'public' and '@Deprecated' not in m.group(1)
                      and '@RestrictTo' not in m.group(1) and m.group(3) != '@interface'
                      and pkg not in exclude_pkgs)
            continue
        m = re.match(r'(ctor|method|field|property|enum_constant) ((?:@\S+ )*)(public|protected) (.*);', s)
        if m and cls and cls_ok:
            kind, ann, vis, rest = m.groups()
            if vis != 'public' or '@Deprecated' in ann or '@RestrictTo' in ann:
                continue
            if kind == 'ctor':
                name = '<init>'
            else:
                decl = rest.split('(')[0] if kind == 'method' else rest.split(' = ')[0]
                name = decl.split()[-1]
                if name in ('Companion', 'INSTANCE'):
                    continue
            yield pkg, cls, kind, name


# --- closed-source libraries: list the API from the AAR with javap -------------------------

def fetch(url):
    with urllib.request.urlopen(url) as r:
        return r.read()


def maven_path(coordinate, version, ext):
    group, artifact = coordinate.split(':')
    return f"{group.replace('.', '/')}/{artifact}/{version}/{artifact}-{version}.{ext}"


def pom_dependency_version(pom, artifact):
    m = re.search(r'<artifactId>' + re.escape(artifact) + r'</artifactId>\s*<version>([^<]+)</version>', pom)
    if not m:
        sys.exit(f'{artifact} not found in POM')
    return m.group(1)


def bom_version():
    toml = open(os.path.join(ROOT, 'gradle', 'libs.versions.toml')).read()
    return re.search(r'^firebase-bom\s*=\s*"([^"]+)"', toml, flags=re.M).group(1)


def download_aar(api, workdir):
    """Resolve the artifact version through the Firebase BOM and download its AAR."""
    bom = fetch(MAVEN_URL + maven_path('com.google.firebase:firebase-bom', bom_version(), 'pom')).decode()
    coordinate, _ = AAR_MODULES[api]
    if api == 'analytics':
        analytics_pom = fetch(MAVEN_URL + maven_path('com.google.firebase:firebase-analytics',
                                                     pom_dependency_version(bom, 'firebase-analytics'), 'pom')).decode()
        version = pom_dependency_version(analytics_pom, 'play-services-measurement-api')
    else:
        version = pom_dependency_version(bom, coordinate.split(':')[1])
    path = os.path.join(workdir, f'{api}.aar')
    open(path, 'wb').write(fetch(MAVEN_URL + maven_path(coordinate, version, 'aar')))
    print(f'  {coordinate}:{version}', file=sys.stderr)
    return path


def find_local_aar(api, aar_dir):
    artifact = AAR_MODULES[api][0].split(':')[1]
    matches = sorted(glob.glob(os.path.join(aar_dir, f'{artifact}-*.aar')))
    if not matches:
        sys.exit(f'no {artifact}-*.aar in {aar_dir}')
    return matches[-1]


def javap_classes(aar_path, package, workdir):
    """Return `javap -v` output for every class in the package (and non-excluded subpackages)."""
    with zipfile.ZipFile(aar_path) as aar:
        jar_path = os.path.join(workdir, os.path.basename(aar_path) + '.classes.jar')
        open(jar_path, 'wb').write(aar.read('classes.jar'))
    prefix = package.replace('.', '/') + '/'
    with zipfile.ZipFile(jar_path) as jar:
        names = []
        for n in jar.namelist():
            if not (n.startswith(prefix) and n.endswith('.class')):
                continue
            rel = n[len(prefix):-len('.class')]
            sub = rel.split('/')[:-1]
            if sub and sub[0] in EXCLUDED_SUBPACKAGES:
                continue
            names.append(n[:-len('.class')].replace('/', '.'))
    if not names:
        sys.exit(f'no classes under {package} in {aar_path}')
    out = subprocess.run(['javap', '-v', '-classpath', jar_path] + names, capture_output=True, text=True)
    if out.returncode:
        sys.exit(out.stderr)
    return out.stdout


def parse_javap(output, package):
    """Yield (package, class, kind, name) for every public, non-deprecated member, matching parse_api."""
    def deprecated(attrs):
        return any(re.search(r'Deprecated: true|(java/lang|kotlin)/Deprecated', a) for a in attrs)

    for chunk in re.split(r'^Classfile ', output, flags=re.M)[1:]:
        m = re.search(r'^(?:[\w ]* )?(?:class|interface|enum|@interface) ([\w.$]+)', chunk, flags=re.M)
        if not m:
            continue
        fqn = m.group(1)
        cls_flags = re.search(r'^  flags: .*$', chunk, flags=re.M).group(0)
        head, _, rest = chunk.partition('\n{\n')
        body, _, tail = rest.partition('\n}\n')
        simple = fqn[len(fqn.rsplit('.', 1)[0]) + 1:]
        if ('ACC_PUBLIC' not in cls_flags or 'ACC_SYNTHETIC' in cls_flags
                or re.search(r'\$\d|\$\$|(^|\$)zz', simple) or deprecated([tail])
                or 'kotlin/Metadata' in tail and 'k=I3' in tail):  # k=3 is a synthetic Kotlin class
            continue
        pkg = fqn.rsplit('.', 1)[0]
        cls = simple.replace('$', '.')
        is_enum = 'ACC_ENUM' in cls_flags

        member = None
        attrs = []
        members = []
        for line in body.split('\n') + ['  ']:
            if line.startswith('  ') and not line.startswith('    '):
                if member:
                    members.append((member, attrs))
                member, attrs = line.strip(), []
            elif member is not None:
                attrs.append(line)
        for decl, attrs in members:
            flags = next((a for a in attrs if a.strip().startswith('flags:')), '')
            if ('ACC_PUBLIC' not in flags or 'ACC_SYNTHETIC' in flags or 'ACC_BRIDGE' in flags
                    or deprecated(attrs) or decl.startswith('static {}')):
                continue
            if '(' in decl:
                name = decl.split('(')[0].split()[-1]
                if name.replace('$', '.') == fqn.replace('$', '.') or name == simple:
                    kind, name = 'ctor', '<init>'
                else:
                    kind = 'method'
                    if is_enum and name in ('values', 'valueOf'):
                        continue
            else:
                name = decl.rstrip(';').split()[-1]
                kind = 'enum_constant' if 'ACC_ENUM' in flags else 'field'
            if '$' in name or name.startswith('zz') or name in ('Companion', 'INSTANCE'):
                continue
            yield pkg, cls, kind, name


def android_sources(moddir):
    return glob.glob(os.path.join(ROOT, moddir, 'src/androidMain/**/*.kt'), recursive=True)


def compat_report_coverage(moddir):
    """(percent, available, counted) from api/android-sdk-compat.txt, for modules that ship the com.google.firebase
    compatibility layer. The report (regenerated by `./gradlew :<module>:androidSourceCompatDump`) already scores every
    public api.txt member the layer provides, so the badge is its percentage; `@hide` members are not counted."""
    path = os.path.join(ROOT, moddir, 'api', 'android-sdk-compat
```

### Core Architecture Module: `firebase-analytics/src/androidMain/kotlin/android/os/Bundle.android.kt`
```
/*
 * Copyright (c) 2026 GitLive Ltd.  Use of this source code is governed by the Apache 2.0 license.
 */

package android.os

import dev.gitlive.firebase.analytics.stub

/*
 * Header stub for android.os.Bundle (see buildSrc utils/HeaderStubs.kt): it only satisfies the `expect` declaration at
 * compile time and is deleted from the compilation output, so the platform class binds at runtime. Every member must
 * exist on the real class with the same JVM signature (verified by the build against the Android platform jar, and
 * against firebase-java-sdk's class on the JVM).
 */
public actual class Bundle : Parcelable {
    public actual constructor()

    public actual constructor(bundle: Bundle)

    public actual fun putString(key: String?, value: String?): Unit = stub()
    public actual fun putInt(key: String?, value: Int): Unit = stub()
    public actual fun putLong(key: String?, value: Long): Unit = stub()
    public actual fun putDouble(key: String?, value: Double): Unit = stub()
    public actual fun putBoolean(key: String?, value: Boolean): Unit = stub()
    public actual fun putBundle(key: String?, value: Bundle?): Unit = stub()
    public actual fun putAll(bundle: Bundle): Unit = stub()

    /** The `items` of an e-commerce event; bundles are parcelable on Android. */
    public fun putParcelableArray(key: String?, value: Array<out Parcelable>?): Unit = stub()

    public actual fun getString(key: String?): String? = stub()
    public actual fun getString(key: String?, defaultValue: String): String = stub()
    public actual fun getInt(key: String?): Int = stub()
    public actual fun getInt(key: String?, defaultValue: Int): Int = stub()
    public actual fun getLong(key: String?): Long = stub()
    public actual fun getLong(key: String?, defaultValue: Long): Long = stub()
    public actual fun getDouble(key: String?): Double = stub()
    public actual fun getDouble(key: String?, defaultValue: Double): Double = stub()
    public actual fun getBoolean(key: String?): Boolean = stub()
    public actual fun getBoolean(key: String?, defaultValue: Boolean): Boolean = stub()
    public actual fun getBundle(key: String?): Bundle? = stub()

    public actual fun containsKey(key: String?): Boolean = stub()
    public actual fun keySet(): Set<String> = stub()
    public actual fun size(): Int = stub()
    public actual fun isEmpty(): Boolean = stub()
    public actual fun remove(key: String?): Unit = stub()
    public actual fun clear(): Unit = stub()

    override fun describeContents(): Int = stub()
    override fun writeToParcel(dest: Parcel, flags: Int): Unit = stub()
}

```

### Core Architecture Module: `firebase-analytics/src/androidMain/kotlin/com/google/firebase/analytics/FirebaseAnalytics.android.kt`
```
/*
 * Copyright (c) 2026 GitLive Ltd.  Use of this source code is governed by the Apache 2.0 license.
 */

package com.google.firebase.analytics

import dev.gitlive.firebase.analytics.SET_CURRENT_SCREEN_DEPRECATED
import android.content.Context
import android.os.Bundle
import com.google.android.gms.tasks.Task
import dev.gitlive.firebase.analytics.internal.NativeAnalytics
import dev.gitlive.firebase.analytics.stub
import kotlin.jvm.JvmField
import kotlin.jvm.JvmStatic

/*
 * Header stub for com.google.firebase:firebase-analytics (see buildSrc utils/HeaderStubs.kt): compiled against, verified
 * to match the real class (the Android SDK's, or firebase-java-sdk's no-op on the JVM), and deleted from the output so
 * the real SDK binds at runtime.
 */
public actual class FirebaseAnalytics private constructor() {
    internal actual val native: NativeAnalytics get() = stub()

    public actual fun logEvent(name: String, params: Bundle?): Unit = stub()

    @Suppress("DEPRECATION_ERROR")
    @Deprecated(SET_CURRENT_SCREEN_DEPRECATED, level = DeprecationLevel.ERROR)
    public actual fun setCurrentScreen(activity: android.app.Activity, screenName: String?, screenClassOverride: String?): Unit = stub()
    public actual fun setDefaultEventParameters(parameters: Bundle?): Unit = stub()
    public actual fun setUserProperty(name: String, value: String?): Unit = stub()
    public actual fun setConsent(consentSettings: Map<ConsentType, ConsentStatus>): Unit = stub()
    public actual fun setAnalyticsCollectionEnabled(enabled: Boolean): Unit = stub()
    public actual fun setUserId(id: String?): Unit = stub()
    public actual fun setSessionTimeoutDuration(milliseconds: Long): Unit = stub()
    public actual fun getAppInstanceId(): Task<String?> = stub()

    @Deprecated("Use getAppInstanceId()", ReplaceWith("getAppInstanceId()"))
    public actual fun getFirebaseInstanceId(): String? = stub()
    public actual fun getSessionId(): Task<Long?> = stub()
    public actual fun resetAnalyticsData(): Unit = stub()

    /** The recommended event names. */
    public actual open class Event protected actual constructor() {
        public actual companion object {
            @JvmField public actual val ADD_PAYMENT_INFO: String = "add_payment_info"

            @JvmField public actual val ADD_SHIPPING_INFO: String = "add_shipping_info"

            @JvmField public actual val ADD_TO_CART: String = "add_to_cart"

            @JvmField public actual val ADD_TO_WISHLIST: String = "add_to_wishlist"

            @JvmField public actual val AD_IMPRESSION: String = "ad_impression"

            @JvmField public actual val APP_OPEN: String = "app_open"

            @JvmField public actual val BEGIN_CHECKOUT: String = "begin_checkout"

            @JvmField public actual val CAMPAIGN_DETAILS: String = "campaign_details"

            @JvmField public actual val EARN_VIRTUAL_CURRENCY: String = "earn_virtual_currency"

            @JvmField public actual val GENERATE_LEAD: String = "generate_lead"

            @JvmField public actual val IN_APP_PURCHASE: String = "in_app_purchase"

            @JvmField public actual val JOIN_GROUP: String = "join_group"

            @JvmField public actual val LEVEL_END: String = "level_end"

            @JvmField public actual val LEVEL_START: String = "level_start"

            @JvmField public actual val LEVEL_UP: String = "level_up"

            @JvmField public actual val LOGIN: String = "login"

            @JvmField public actual val POST_SCORE: String = "post_score"

            @JvmField public actual val PURCHASE: String = "purchase"

            @JvmField public actual val REFUND: String = "refund"

            @JvmField public actual val REMOVE_FROM_CART: String = "remove_from_cart"

            @JvmField public actual val SCREEN_VIEW: String = "screen_view"

            @JvmField public actual val SEARCH: String = "search"

            @JvmField public actual val SELECT_CONTENT: String = "select_content"

            @JvmField public actual val SELECT_ITEM: String = "select_item"

            @JvmField public actual val SELECT_PROMOTION: String = "select_promotion"

            @JvmField public actual val SHARE: String = "share"

            @JvmField public actual val SIGN_UP: String = "sign_up"

            @JvmField public actual val SPEND_VIRTUAL_CURRENCY: String = "spend_virtual_currency"

            @JvmField public actual val TUTORIAL_BEGIN: String = "tutorial_begin"

            @JvmField public actual val TUTORIAL_COMPLETE: String = "tutorial_complete"

            @JvmField public actual val UNLOCK_ACHIEVEMENT: String = "unlock_achievement"

            @JvmField public actual val VIEW_CART: String = "view_cart"

            @JvmField public actual val VIEW_ITEM: String = "view_item"

            @JvmField public actual val VIEW_ITEM_LIST: String = "view_item_list"

            @JvmField public actual val VIEW_PROMOTION: String = "view_promotion"

            @JvmField public actual val VIEW_SEARCH_RESULTS: String = "view_search_results"
        }
    }

    /** The recommended parameter names. */
    public actual open class Param protected actual constructor() {
        public actual companion object {
            @JvmField public actual val ACHIEVEMENT_ID: String = "achievement_id"

            @JvmField public actual val ACLID: String = "aclid"

            @JvmField public actual val AD_FORMAT: String = "ad_format"

            @JvmField public actual val AD_PLATFORM: String = "ad_platform"

            @JvmField public actual val AD_SOURCE: String = "ad_source"

            @JvmField public actual val AD_UNIT_NAME: String = "ad_unit_name"

            @JvmField public actual val AFFILIATION: String = "affiliation"

            @JvmField public actual val CAMPAIGN: String = "campaign"

            @JvmField public actual val CAMPAIGN_ID: String = "campaign_id"

            @JvmField public actual val CHARACTER: String = "character"

            @JvmField public actual val CONTENT: String = "content"

            @JvmField public actual val CONTENT_TYPE: String = "content_type"

            @JvmField public actual val COUPON: String = "coupon"

            @JvmField public actual val CP1: String = "cp1"

            @JvmField public actual val CREATIVE_FORMAT: String = "creative_format"

            @JvmField public actual val CREATIVE_NAME: String = "creative_name"

            @JvmField public actual val CREATIVE_SLOT: String = "creative_slot"

            @JvmField public actual val CURRENCY: String = "currency"

            @JvmField public actual val DESTINATION: String = "destination"

            @JvmField public actual val DISCOUNT: String = "discount"

            @JvmField public actual val END_DATE: String = "end_date"

            @JvmField public actual val EXTEND_SESSION: String = "extend_session"

            @JvmField public actual val FLIGHT_NUMBER: String = "flight_number"

            @JvmField public actual val FREE_TRIAL: String = "free_trial"

            @JvmField public actual val GROUP_ID: String = "group_id"

            @JvmField public actual val INDEX: String = "index"

            @JvmField public actual val ITEMS: String = "items"

            @JvmField public actual val ITEM_BRAND: String = "item_brand"

            @JvmField public actual val ITEM_CATEGORY: String = "item_category"

            @JvmField public actual val ITEM_CATEGORY2: String = "item_category2"

            @JvmField public actual val ITEM_CATEGORY3: String = "item_category3"

            @JvmField public actual val ITEM_CATEGORY4: String = "item_category4"

            @JvmField public actual val ITEM_CATEGORY5: String = "item_category5"

            @JvmField public actual val ITEM_ID: String = "item_id"

            @JvmField public actual val ITEM_LIST_ID: String = "item_list_id"

            @JvmField public actual val ITEM_LIST_NAME: String = "item_list_name"

            @JvmField public actual val ITEM_NAME: String = "item_name"

            @JvmField public actual val ITEM_VARIANT: String = "item_variant"

            @JvmField public actual val LEVEL: String = "level"

            @JvmField public actual val LEVEL_NAME: String = "level_name"

            @JvmField public actual val LOCATION: String = "location"

            @JvmField public actual val LOCATION_ID: String = "location_id"

            @JvmField public actual val MARKETING_TACTIC: String = "marketing_tactic"

            @JvmField public actual val MEDIUM: String = "medium"

            @JvmField public actual val METHOD: String = "method"

            @JvmField public actual val NUMBER_OF_NIGHTS: String = "number_of_nights"

            @JvmField public actual val NUMBER_OF_PASSENGERS: String = "number_of_passengers"

            @JvmField public actual val NUMBER_OF_ROOMS: String = "number_of_rooms"

            @JvmField public actual val ORIGIN: String = "origin"

            @JvmField public actual val PAYMENT_TYPE: String = "payment_type"

            @JvmField public actual val PRICE: String = "price"

            @JvmField public actual val PRICE_IS_DISCOUNTED: String = "price_is_discounted"

            @JvmField public actual val PRODUCT_ID: String = "product_id"

            @JvmField public actual val PRODUCT_NAME: String = "product_name"

            @JvmField public actual val PROMOTION_ID: String = "promotion_id"

            @JvmField public actual val PROMOTION_NAME: String = "promotion_name"

            @JvmField public actual val QUANTITY: String = "quantity"

            @JvmField public actual val SCORE: String = "score"

            @JvmField public actual val SCREEN_CLASS: String = "screen_class"

            @JvmField public actual val SCREEN_NAME: String = "screen_name"

            @JvmField public actual val SEARCH_TERM: String = "search_term"

            @JvmField public actual val SHIPPING: String = "shipping"

            @JvmField public actual val SHIPPING_TIER: String = "ship
```

### Core Architecture Module: `firebase-analytics/src/androidMain/kotlin/dev/gitlive/firebase/analytics/HeaderStub.kt`
```
/*
 * Copyright (c) 2026 GitLive Ltd.  Use of this source code is governed by the Apache 2.0 license.
 */

package dev.gitlive.firebase.analytics

internal fun stub(): Nothing = throw UnsupportedOperationException("Header stub; the real Firebase Android SDK class is used at runtime")

```

### Core Architecture Module: `firebase-analytics/src/androidMain/kotlin/dev/gitlive/firebase/analytics/analytics.android.kt`
```
/*
 * Copyright (c) 2026 GitLive Ltd.  Use of this source code is governed by the Apache 2.0 license.
 */

@file:JvmName("analyticsAndroid")
@file:JvmMultifileClass

package dev.gitlive.firebase.analytics

/** The Firebase Android SDK object this wraps. */
public val FirebaseAnalytics.android: com.google.firebase.analytics.FirebaseAnalytics get() = compat

```

### Core Architecture Module: `firebase-analytics/src/androidMain/kotlin/dev/gitlive/firebase/analytics/internal/Native.android.kt`
```
/*
 * Copyright (c) 2026 GitLive Ltd.  Use of this source code is governed by the Apache 2.0 license.
 */

package dev.gitlive.firebase.analytics.internal

import android.os.Bundle
import com.google.android.gms.tasks.Task
import com.google.firebase.FirebaseApp
import com.google.firebase.analytics.FirebaseAnalytics
import com.google.firebase.analytics.analytics
import dev.gitlive.firebase.analytics.stub

/** Unused on Android and the JVM, where [FirebaseAnalytics] is a header stub for the real class. */
internal actual class NativeAnalytics {
    actual fun logEvent(name: String, params: Bundle?): Unit = stub()
    actual fun setDefaultEventParameters(parameters: Bundle?): Unit = stub()
    actual fun setUserProperty(name: String, value: String?): Unit = stub()
    actual fun setConsent(consentSettings: Map<FirebaseAnalytics.ConsentType, FirebaseAnalytics.ConsentStatus>): Unit = stub()
    actual fun setAnalyticsCollectionEnabled(enabled: Boolean): Unit = stub()
    actual fun setUserId(id: String?): Unit = stub()
    actual fun setSessionTimeoutDuration(milliseconds: Long): Unit = stub()
    actual fun getAppInstanceId(): Task<String?> = stub()
    actual fun getFirebaseInstanceId(): String? = stub()
    actual fun getSessionId(): Task<Long?> = stub()
    actual fun resetAnalyticsData(): Unit = stub()
}

internal actual fun nativeAnalytics(app: FirebaseApp?): NativeAnalytics = stub()

/** Analytics is per process on Android and the JVM; `Firebase.analytics` is the real SDK's `AnalyticsKt.getAnalytics`. */
internal actual fun compatAnalytics(app: FirebaseApp?): FirebaseAnalytics = com.google.firebase.Firebase.analytics

internal actual fun Map<String, Any?>.toBundle(): Bundle = Bundle().also { bundle ->
    forEach { (key, value) ->
        when (value) {
            null -> bundle.putString(key, null)
            is String -> bundle.putString(key, value)
            is Int -> bundle.putInt(key, value)
            is Long -> bundle.putLong(key, value)
            is Float -> bundle.putDouble(key, value.toDouble())
            is Double -> bundle.putDouble(key, value)
            is Boolean -> bundle.putBoolean(key, value)
            is Bundle -> bundle.putBundle(key, value)
            is Map<*, *> -> bundle.putBundle(key, value.toStringKeyedBundle())
            is Array<*> -> bundle.putBundleArray(key, value.map { it.toBundleElement(key) }.toTypedArray())
            is List<*> -> bundle.putBundleArray(key, value.map { it.toBundleElement(key) }.toTypedArray())
            else -> throw IllegalArgumentException("Unsupported analytics parameter type ${value::class} for $key")
        }
    }
}

private fun Map<*, *>.toStringKeyedBundle(): Bundle = entries.associate { (k, v) -> k.toString() to v }.toBundle()

/** An element of an `items` array: a bundle or a map of one. */
private fun Any?.toBundleElement(key: String): Bundle = when (this) {
    is Bundle -> this
    is Map<*, *> -> toStringKeyedBundle()
    else -> throw IllegalArgumentException("Unsupported analytics parameter element type ${this?.let { it::class }} in $key")
}

internal actual fun Bundle.putBundleArray(key: String?, value: Array<Bundle>): Unit = putParcelableArray(key, value)

```

### Core Architecture Module: `firebase-analytics/src/appleMain/kotlin/com/google/firebase/analytics/FirebaseAnalytics.apple.kt`
```
/*
 * Copyright (c) 2026 GitLive Ltd.  Use of this source code is governed by the Apache 2.0 license.
 */

package com.google.firebase.analytics

import dev.gitlive.firebase.analytics.SET_CURRENT_SCREEN_DEPRECATED
import android.content.Context
import android.os.Bundle
import com.google.android.gms.tasks.Task
import dev.gitlive.firebase.analytics.internal.NativeAnalytics
import dev.gitlive.firebase.analytics.internal.compatAnalytics

/** Real code over the platform SDK through [native]; see the common declaration. */
public actual class FirebaseAnalytics private constructor(internal actual val native: NativeAnalytics) {
    public actual fun logEvent(name: String, params: Bundle?): Unit = native.logEvent(name, params)

    @Suppress("DEPRECATION_ERROR")
    @Deprecated(SET_CURRENT_SCREEN_DEPRECATED, level = DeprecationLevel.ERROR)
    public actual fun setCurrentScreen(activity: android.app.Activity, screenName: String?, screenClassOverride: String?): Unit = throw UnsupportedOperationException(SET_CURRENT_SCREEN_DEPRECATED)

    public actual fun setDefaultEventParameters(parameters: Bundle?): Unit = native.setDefaultEventParameters(parameters)

    public actual fun setUserProperty(name: String, value: String?): Unit = native.setUserProperty(name, value)

    public actual fun setConsent(consentSettings: Map<ConsentType, ConsentStatus>): Unit = native.setConsent(consentSettings)

    public actual fun setAnalyticsCollectionEnabled(enabled: Boolean): Unit = native.setAnalyticsCollectionEnabled(enabled)

    public actual fun setUserId(id: String?): Unit = native.setUserId(id)

    /** The session timeout in [milliseconds]. */
    public actual fun setSessionTimeoutDuration(milliseconds: Long): Unit = native.setSessionTimeoutDuration(milliseconds)

    public actual fun getAppInstanceId(): Task<String?> = native.getAppInstanceId()

    @Deprecated("Use getAppInstanceId()", ReplaceWith("getAppInstanceId()"))
    public actual fun getFirebaseInstanceId(): String? = native.getFirebaseInstanceId()

    public actual fun getSessionId(): Task<Long?> = native.getSessionId()

    public actual fun resetAnalyticsData(): Unit = native.resetAnalyticsData()

    override fun equals(other: Any?): Boolean = other is FirebaseAnalytics && other.native == native

    override fun hashCode(): Int = native.hashCode()

    override fun toString(): String = "FirebaseAnalytics"

    /** The recommended event names. */
    public actual open class Event protected actual constructor() {
        public actual companion object {
            public actual val ADD_PAYMENT_INFO: String = "add_payment_info"
            public actual val ADD_SHIPPING_INFO: String = "add_shipping_info"
            public actual val ADD_TO_CART: String = "add_to_cart"
            public actual val ADD_TO_WISHLIST: String = "add_to_wishlist"
            public actual val AD_IMPRESSION: String = "ad_impression"
            public actual val APP_OPEN: String = "app_open"
            public actual val BEGIN_CHECKOUT: String = "begin_checkout"
            public actual val CAMPAIGN_DETAILS: String = "campaign_details"
            public actual val EARN_VIRTUAL_CURRENCY: String = "earn_virtual_currency"
            public actual val GENERATE_LEAD: String = "generate_lead"
            public actual val IN_APP_PURCHASE: String = "in_app_purchase"
            public actual val JOIN_GROUP: String = "join_group"
            public actual val LEVEL_END: String = "level_end"
            public actual val LEVEL_START: String = "level_start"
            public actual val LEVEL_UP: String = "level_up"
            public actual val LOGIN: String = "login"
            public actual val POST_SCORE: String = "post_score"
            public actual val PURCHASE: String = "purchase"
            public actual val REFUND: String = "refund"
            public actual val REMOVE_FROM_CART: String = "remove_from_cart"
            public actual val SCREEN_VIEW: String = "screen_view"
            public actual val SEARCH: String = "search"
            public actual val SELECT_CONTENT: String = "select_content"
            public actual val SELECT_ITEM: String = "select_item"
            public actual val SELECT_PROMOTION: String = "select_promotion"
            public actual val SHARE: String = "share"
            public actual val SIGN_UP: String = "sign_up"
            public actual val SPEND_VIRTUAL_CURRENCY: String = "spend_virtual_currency"
            public actual val TUTORIAL_BEGIN: String = "tutorial_begin"
            public actual val TUTORIAL_COMPLETE: String = "tutorial_complete"
            public actual val UNLOCK_ACHIEVEMENT: String = "unlock_achievement"
            public actual val VIEW_CART: String = "view_cart"
            public actual val VIEW_ITEM: String = "view_item"
            public actual val VIEW_ITEM_LIST: String = "view_item_list"
            public actual val VIEW_PROMOTION: String = "view_promotion"
            public actual val VIEW_SEARCH_RESULTS: String = "view_search_results"
        }
    }

    /** The recommended parameter names. */
    public actual open class Param protected actual constructor() {
        public actual companion object {
            public actual val ACHIEVEMENT_ID: String = "achievement_id"
            public actual val ACLID: String = "aclid"
            public actual val AD_FORMAT: String = "ad_format"
            public actual val AD_PLATFORM: String = "ad_platform"
            public actual val AD_SOURCE: String = "ad_source"
            public actual val AD_UNIT_NAME: String = "ad_unit_name"
            public actual val AFFILIATION: String = "affiliation"
            public actual val CAMPAIGN: String = "campaign"
            public actual val CAMPAIGN_ID: String = "campaign_id"
            public actual val CHARACTER: String = "character"
            public actual val CONTENT: String = "content"
            public actual val CONTENT_TYPE: String = "content_type"
            public actual val COUPON: String = "coupon"
            public actual val CP1: String = "cp1"
            public actual val CREATIVE_FORMAT: String = "creative_format"
            public actual val CREATIVE_NAME: String = "creative_name"
            public actual val CREATIVE_SLOT: String = "creative_slot"
            public actual val CURRENCY: String = "currency"
            public actual val DESTINATION: String = "destination"
            public actual val DISCOUNT: String = "discount"
            public actual val END_DATE: String = "end_date"
            public actual val EXTEND_SESSION: String = "extend_session"
            public actual val FLIGHT_NUMBER: String = "flight_number"
            public actual val FREE_TRIAL: String = "free_trial"
            public actual val GROUP_ID: String = "group_id"
            public actual val INDEX: String = "index"
            public actual val ITEMS: String = "items"
            public actual val ITEM_BRAND: String = "item_brand"
            public actual val ITEM_CATEGORY: String = "item_category"
            public actual val ITEM_CATEGORY2: String = "item_category2"
            public actual val ITEM_CATEGORY3: String = "item_category3"
            public actual val ITEM_CATEGORY4: String = "item_category4"
            public actual val ITEM_CATEGORY5: String = "item_category5"
            public actual val ITEM_ID: String = "item_id"
            public actual val ITEM_LIST_ID: String = "item_list_id"
            public actual val ITEM_LIST_NAME: String = "item_list_name"
            public actual val ITEM_NAME: String = "item_name"
            public actual val ITEM_VARIANT: String = "item_variant"
            public actual val LEVEL: String = "level"
            public actual val LEVEL_NAME: String = "level_name"
            public actual val LOCATION: String = "location"
            public actual val LOCATION_ID: String = "location_id"
            public actual val MARKETING_TACTIC: String = "marketing_tactic"
            public actual val MEDIUM: String = "medium"
            public actual val METHOD: String = "method"
            public actual val NUMBER_OF_NIGHTS: String = "number_of_nights"
            public actual val NUMBER_OF_PASSENGERS: String = "number_of_passengers"
            public actual val NUMBER_OF_ROOMS: String = "number_of_rooms"
            public actual val ORIGIN: String = "origin"
            public actual val PAYMENT_TYPE: String = "payment_type"
            public actual val PRICE: String = "price"
            public actual val PRICE_IS_DISCOUNTED: String = "price_is_discounted"
            public actual val PRODUCT_ID: String = "product_id"
            public actual val PRODUCT_NAME: String = "product_name"
            public actual val PROMOTION_ID: String = "promotion_id"
            public actual val PROMOTION_NAME: String = "promotion_name"
            public actual val QUANTITY: String = "quantity"
            public actual val SCORE: String = "score"
            public actual val SCREEN_CLASS: String = "screen_class"
            public actual val SCREEN_NAME: String = "screen_name"
            public actual val SEARCH_TERM: String = "search_term"
            public actual val SHIPPING: String = "shipping"
            public actual val SHIPPING_TIER: String = "shipping_tier"
            public actual val SOURCE: String = "source"
            public actual val SOURCE_PLATFORM: String = "source_platform"
            public actual val START_DATE: String = "start_date"
            public actual val SUBSCRIPTION: String = "subscription"
            public actual val SUCCESS: String = "success"
            public actual val TAX: String = "tax"
            public actual val TERM: String = "term"
            public actual val TRANSACTION_ID: String = "transaction_id"
            public actual val TRAVEL_CLASS: String = "travel_class"
            public actual val VALUE: String = "value"
            public actual val VIRTUAL_CURRENCY_NAME: String = "virtual_currency_name"
    
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #834** (2026-12-12): **Desktop Installation fails to launch JVM for Firebase.initialize**
  *Symptoms*: my code works in the IDE but fails in the installation 				val context = Application()   // must be non-null 				val firebaseApp = Firebase.initialize( 						context = context, 						options = options 				)  in the installed exe, this fails on the context. I added try/catch code to try Application() and null as the context. the debug trace shows this 2026-06-28 at 09:08:39.273477900  OWJ_Locker starts App() 2026-06-28 at 09:08:40.861083600  OWJ_Locker main onApplicationStart before 2026-06-28 at 09:08:41.011296700  OWJ_Locker main onApplicationStart after 2026-06-28 at 09:08:41.020287800  OWJ_Locker starts - initialization completed 2026-06-28 at 09:08:41.052422300  Firebase init - Step 1: Starting 2026-06-28 at 09:08:41.059725400  Firebase init - Step 2: Platform initialized 2026-06-28 at 09:08:41.065322300  Firebase init - Step 3: Options created: owjpwd-554f1 2026-06-28 at 09:08:41.071462600  Firebase init - Step 4: Calling Firebase.initialize... 2026-06-28 at 09:08:41.078349800  Firebase init - Step 5: - starting with Application() 2026-06-28 at 09:08:47.129975100   owjLoginButton Sign in with the kmauthclicked start 2026-06-28 at 09:08:47.140974400   owjLoginButton start signin loginClicked  clicked end 2026-06-28 at 09:08:47.153493600  start signin loginClicked 2026-06-28 at 09:08:52.393439400  owjLoginButton result: Success(KMAuthUser()) 2026-06-28 at 09:08:52.407440700  owjLoginButton result Exception during sign in: **FirebaseApp with name [DEFAULT] doesn't exist.** 
  **Post-Mortem & Fix Analysis**:
  > Your instinct that packaging is stripping something is very likely right, and there are two concrete things to check — plus one reason your own instrumentation isn't showing you the error.  **First, this isn't code in this library.** On JVM, `Firebase.initialize` is a one-line delegation into `firebase-java-sdk`:  ```kotlin // firebase-app/src/androidMain/.../firebase.kt — the JVM target compiles these Android sources public actual fun Firebase.initialize(context: Any?, options: FirebaseOptions): FirebaseApp =     FirebaseApp(com.google.firebase.FirebaseApp.initializeApp(context as Context, options.toAndroid())) ```  So `FirebaseApp with name [DEFAULT] doesn't exist` later is just the downstream symptom: `initializeApp` never completed, so no default app was ever registered. Your log agrees — there's a "Step 5" and no step after it.  **Why your try/catch shows nothing.** This is the thing I'd fix first, because right now you're flying blind. A missing class in a stripped runtime surfac
  > The "FirebaseApp with name [DEFAULT] doesn't exist" error is a downstream symptom: `Firebase.initialize` failed inside `firebase-java-sdk` in the packaged build, and `catch (e: Exception)` hides the cause because a missing class surfaces as an `Error`. Catch `Throwable` and print the cause chain to see the real failure. With Compose Desktop's jlink/jpackage runtime the usual culprit is missing JDK modules: try `nativeDistributions { includeAllModules = true }`, then narrow it down (e.g. `java.naming`, `java.sql`, `java.management`, `jdk.crypto.ec`, `jdk.unsupported`). If you build a fat jar, merge the `META-INF/services` files. Please reopen with the stack trace if this doesn't resolve it on 3.0.0.  --- _Generated by [Claude Code](https://claude.ai/code)_

- **Issue #833** (2026-09-21): **Crash associated with FirebaseOptions**
  *Symptoms*: version: 2.4.0 platform: iOS  Hi, the app crashes when I try to access the “options” field (Firebase.app.**options**).  ``` Fatal Exception: NSInvalidArgumentException 0  CoreFoundation                 0x11523c __exceptionPreprocess 1  libobjc.A.dylib                0x31224 objc_exception_throw 2  CoreFoundation                 0x1861d4 -[NSObject(NSObject) __retain_OA] 3  CoreFoundation                 0x6352c ___forwarding___ 4  CoreFoundation                 0x6de60 _CF_forwarding_prep_0 5  xxx        0x3881a48 kfun:dev.gitlive.firebase.FirebaseApp#<get-options>(){}dev.gitlive.firebase.FirebaseOptions + 32 (firebase.kt:32) ```  I suppose the cause of this issue is the removal of the field trackingID from FirebaseCore in version 12.0.0: https://github.com/firebase/firebase-ios-sdk/releases/tag/12.0.0 https://github.com/firebase/firebase-ios-sdk/blob/main/FirebaseCore/CHANGELOG.md#firebase-1200  AI _Why Are There No Compilation Errors?_  _Objective-C (and therefore Kotlin/Native interop) does not verify selector existence at compile time. A call like [FIROptions trackingID] uses dynamic message dispatch, so the compiler has no way of knowing whether the method actually exists until it is invoked at runtime. As a result: ✅ Compilation — succeeds without any errors ✅ Application startup — works fine as long as that code path is not executed ❌ Runtime — the app crashes only when setUserId is called, because that's when [FIROptions trackingID] sends a message to a non-existent s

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

### Incident Patch 1: `163088f4` (2026-12-23)
**Commit Message**: 3.0.x fixes: restore the MutableData transaction API, fix Apple auth listeners (#978), missing properties (#971), NSDecimalNumber and analytics Longs (#979)

* Read NSDecimalNumber as a number and send analytics numbers as CFNumbers on Apple

Ports two 2.x fixes to the 3.0 code:

- NSDecimalNumber (#917): the iOS SDK can return a number the server sent
  with many digits as an NSDecimalNumber, which Kotlin/Native does not map to a
  Kotlin number, so decoding it failed. The format's Apple platformLeaf and the
  dev.gitlive decoders now read one from its decimal text, as a Long when
  whole and a Double otherwise.
- Long analytics parameters (#911): a Kotlin number reaches FIRAnalytics as
  Kotlin/Native's own NSNumber subclass, and a Long parameter passed that way
  is dropped. The parameter dictionary is now written through CoreFoundation,
  so its numbers are CFNumbers and its booleans kCFBooleanTrue/False, nested
  items included.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01Kfhzm5ED3yLusvRv5ZGhWx

* Restore the MutableData transaction API, lock the Apple auth listeners, and fail on missing properties

- Restore DatabaseRef

**File**: `firebase-analytics/src/androidSdkCompatTest/kotlin/dev/gitlive/firebase/analytics/AndroidSdkSourceCompatTest.kt` (modified, +5/-1)
```diff
@@ -15,6 +15,7 @@ import com.google.firebase.analytics.analytics
 import com.google.firebase.analytics.logEvent
 import com.google.firebase.analytics.setConsent
 import com.google.firebase.FirebaseApp
+import com.google.firebase.FirebaseException
 import com.google.firebase.initialize
 import dev.gitlive.firebase.UnsupportedOnJs
 import dev.gitlive.firebase.apps
@@ -23,6 +24,7 @@ import kotlin.test.BeforeTest
 import kotlin.test.Test
 import kotlin.test.assertEquals
 import kotlin.test.assertFalse
+import kotlin.test.assertIs
 import kotlin.test.assertNull
 import kotlin.test.assertTrue
 
@@ -92,7 +94,9 @@ class AndroidSdkSourceCompatTest {
             analyticsStorage = FirebaseAnalytics.ConsentStatus.GRANTED
             adPersonalization = FirebaseAnalytics.ConsentStatus.DENIED
         }
-        analytics.getSessionId().await()
+        // A session ID needs the analytics service running: the iOS SDK reports "Analytics uninitialized" in a test bundle
+        // set up with placeholder options, which reaches Kotlin as a FirebaseException, as on Android
+        runCatching { analytics.getSessionId().await() }.exceptionOrNull()?.let { assertIs<FirebaseException>(it, it.toString()) }
         analytics.resetAnalyticsData()
     }
 
```

**File**: `firebase-analytics/src/appleMain/kotlin/dev/gitlive/firebase/analytics/internal/Native.apple.kt` (modified, +95/-1)
```diff
@@ -12,7 +12,30 @@ import com.google.android.gms.tasks.TaskCompletionSource
 import com.google.firebase.FirebaseApp
 import com.google.firebase.FirebaseException
 import com.google.firebase.analytics.FirebaseAnalytics
+import kotlinx.cinterop.DoubleVar
+import kotlinx.cinterop.LongVar
+import kotlinx.cinterop.alloc
+import kotlinx.cinterop.memScoped
+import kotlinx.cinterop.ptr
+import kotlinx.cinterop.reinterpret
+import kotlinx.cinterop.value
+import platform.CoreFoundation.CFArrayAppendValue
+import platform.CoreFoundation.CFDictionarySetValue
+import platform.CoreFoundation.CFNumberCreate
+import platform.CoreFoundation.CFRelease
+import platform.CoreFoundation.CFTypeRef
+import platform.CoreFoundation.kCFAllocatorDefault
+import platform.CoreFoundation.kCFBooleanFalse
+import platform.CoreFoundation.kCFBooleanTrue
+import platform.CoreFoundation.kCFNumberFloat64Type
+import platform.CoreFoundation.kCFNumberSInt64Type
+import platform.Foundation.CFBridgingRetain
+import platform.Foundation.NSArray
 import platform.Foundation.NSError
+import platform.Foundation.NSMutableArray
+import platform.Foundation.NSMutableDictionary
+import platform.Foundation.NSNull
+import platform.Foundation.arrayWithObject
 
 /** Firebase Analytics over `FIRAnalytics`, whose API is static: there is one client per process. */
 internal actual class NativeAnalytics(val ios: FIRAnalytics.Companion) {
@@ -53,4 +76,75 @@ private val instance = NativeAnalytics(FIRAnalytics)
 
 internal actual fun nativeAnalytics(app: FirebaseApp?): NativeAnalytics = instance
 
-private fun Map<String, Any?>.toIos(): Map<Any?, Any?> = entries.associate<_, Any?, Any?> { (key, value) -> key to value }
+/**
+ * The parameters as the `NSDictionary` `FIRAnalytics` takes, with Foundation's own numbers and booleans in it.
+ *
+ * A Kotlin number handed to the iOS SDK as it is arrives as Kotlin/Native's own `NSNumber` subclass, and Firebase Analytics
+ * drops a `Long` parameter passed that way (#911). Kotlin/Native turns a Foundation number back into a Kotlin one wherever
+ * Kotlin code holds it, so the dictionary is written through the CoreFoundation API, where a number is a `CFNumber` and a
+ * boolean `kCFBooleanTrue`/`kCFBooleanFalse` that Kotlin never sees; the Kotlin view of the dictionary passes the
+ * Foundation object, as it is, to the SDK. Nested maps and lists (the `items` parameter) are written the same way.
+ */
+@Suppress("UNCHECKED_CAST")
+internal fun Map<String, Any?>.toIos(): Map<Any?, Any?> {
+    val dictionary = NSMutableDictionary()
+    withCFRef(dictionary) { cfDictionary ->
+        forEach { (key, value) -> withCFRef(key) { cfKey -> withCFValue(value) { CFDictionarySetValue(cfDictionary.reinterpret(), cfKey, it) } } }
+    }
+    return kotlinView(dictionary) as Map<Any?, Any?>
+}
+
+private fun List<*>.toIos(): List<*> {
+    val array = NSMutableArray()
+    withCFRef(array) { cfArray -> forEach { element -> withCFValue(element) { CFArrayAppendValue(cfArray.reinterpret(), it) } } }
+    return kotlinView(array) as List<*>
+}
+
+/** The Kotlin collection Kotlin/Native gives for a Foundation [collection] it meets as an `id`: a view of it. */
+private fun kotlinView(collection: Any): Any? = NSArray.arrayWithObject(collection)[0]
+
+/** Runs [block] with the Foundation object behind [value] as a retained CoreFoundation reference. */
+private inline fun <T> withCFRef(value: Any, block: (CFTypeRef) -> T): T {
+    val ref = checkNotNull(CFBridgingRetain(value))
+    try {
+        return block(ref)
+    } finally {
+        CFRelease(ref)
+    }
+}
+
+/** Runs [block] with the CoreFoundation reference to store for a parameter value. */
+private inline fun <T> withCFValue(value: Any?, block: (CFTypeRef?) -> T): T = when (value) {
+    is Boolean -> block(if (value) kCFBooleanTrue else kCFBooleanFalse)
+    is Double, is Float -> withCFNumber((value as Number).toDouble(), block)
+    is Long, is Int, is Short, is Byte -> withCFNumber((value as Number).toLong(), block)
+    is Map<*, *> -> withCFRef(value.entries.associate { (key, element) -> key.toString() to element }.toIos(), block)
+    is List<*> -> withCFRef(value.toIos(), block)
+    else -> withCFRef(value ?: NSNull.`null`(), block)
+}
+
+private inline fun <T> withCFNumber(value: Long, block: (CFTypeRef?) -> T): T {
+    val number = memScoped {
+        val bits = alloc<LongVar>()
+        bits.value = value
+        CFNumberCreate(kCFAllocatorDefault, kCFNumberSInt64Type, bits.ptr)
+    }
+    try {
+        return block(number)
+    } finally {
+        number?.let { CFRelease(it) }
+    }
+}
+
+private inline fun <T> withCFNumber(value: Double, block: (CFTypeRef?) -> T): T {
+    val number = memScoped {
+        val bits = alloc<DoubleVar>()
+        bits.value = value
+        CFNumberCreate(kCFAllocatorDefault, kCFNumberFloat64Type, bits.ptr)
+    }
+    try {
+        return block(number)
+    } finally {
+        number?.let { CFRelease(it) }
+    }
+}
```

**File**: `firebase-analytics/src/appleTest/kotlin/dev/gitlive/firebase/analytics/internal/ParametersTest.kt` (added, +83/-0)
```diff
@@ -0,0 +1,83 @@
+/*
+ * Copyright (c) 2026 GitLive Ltd.  Use of this source code is governed by the Apache 2.0 license.
+ */
+
+package dev.gitlive.firebase.analytics.internal
+
+import kotlinx.cinterop.COpaquePointer
+import kotlinx.cinterop.DoubleVar
+import kotlinx.cinterop.LongVar
+import kotlinx.cinterop.alloc
+import kotlinx.cinterop.memScoped
+import kotlinx.cinterop.ptr
+import kotlinx.cinterop.reinterpret
+import kotlinx.cinterop.value
+import platform.CoreFoundation.CFArrayGetValueAtIndex
+import platform.CoreFoundation.CFBooleanGetTypeID
+import platform.CoreFoundation.CFBooleanGetValue
+import platform.CoreFoundation.CFDictionaryGetValue
+import platform.CoreFoundation.CFGetTypeID
+import platform.CoreFoundation.CFNumberGetTypeID
+import platform.CoreFoundation.CFNumberGetValue
+import platform.CoreFoundation.CFRelease
+import platform.CoreFoundation.kCFNumberFloat64Type
+import platform.CoreFoundation.kCFNumberSInt64Type
+import platform.Foundation.CFBridgingRetain
+import kotlin.test.Test
+import kotlin.test.assertEquals
+import kotlin.test.assertNotNull
+
+// Firebase Analytics drops a Long parameter that reaches it as Kotlin/Native's NSNumber subclass (#911), so the
+// parameters are written as CoreFoundation numbers; they are read back here through CoreFoundation, where Kotlin/Native
+// does not turn them into Kotlin values.
+class ParametersTest {
+
+    @Test
+    fun writesNumbersAndBooleansAsCoreFoundationValues() {
+        val parameters = mapOf(
+            "long" to 5_000_000_000L,
+            "int" to 3,
+            "double" to 1.5,
+            "flag" to true,
+            "text" to "value",
+            "items" to listOf(mapOf("quantity" to 7L)),
+        ).toIos()
+        val dictionary = checkNotNull(CFBridgingRetain(parameters))
+        try {
+            assertEquals(5_000_000_000L, longValue(dictionary.value("long")))
+            assertEquals(3L, longValue(dictionary.value("int")))
+            assertEquals(1.5, doubleValue(dictionary.value("double")))
+            val flag = dictionary.value("flag")
+            assertEquals(CFBooleanGetTypeID(), CFGetTypeID(flag))
+            assertEquals(true, CFBooleanGetValue(flag?.reinterpret()))
+            assertEquals("value", parameters["text"])
+            val item = CFArrayGetValueAtIndex(dictionary.value("items")?.reinterpret(), 0)
+            assertEquals(7L, longValue(item?.value("quantity")))
+        } finally {
+            CFRelease(dictionary)
+        }
+    }
+
+    private fun COpaquePointer.value(key: String): COpaquePointer? {
+        val cfKey = checkNotNull(CFBridgingRetain(key))
+        try {
+            return assertNotNull(CFDictionaryGetValue(reinterpret(), cfKey), key)
+        } finally {
+            CFRelease(cfKey)
+        }
+    }
+
+    private fun longValue(number: COpaquePointer?): Long = memScoped {
+        assertEquals(CFNumberGetTypeID(), CFGetTypeID(number))
+        val value = alloc<LongVar>()
+        CFNumberGetValue(number?.reinterpret(), kCFNumberSInt64Type, value.ptr)
+        value.value
+    }
+
+    private fun doubleValue(number: COpaquePointer?): Double = memScoped {
+        assertEquals(CFNumberGetTypeID(), CFGetTypeID(number))
+        val value = alloc<DoubleVar>()
+        CFNumberGetValue(number?.reinterpret(), kCFNumberFloat64Type, value.ptr)
+        value.value
+    }
+}
```

**File**: `firebase-app/src/appleMain/kotlin/com/google/firebase/serialization/Platform.apple.kt` (modified, +13/-1)
```diff
@@ -14,6 +14,7 @@ import platform.CoreFoundation.kCFBooleanFalse
 import platform.CoreFoundation.kCFBooleanTrue
 import platform.Foundation.CFBridgingRetain
 import platform.Foundation.NSArray
+import platform.Foundation.NSDecimalNumber
 import platform.Foundation.NSMutableArray
 import platform.Foundation.NSMutableDictionary
 import platform.Foundation.NSNull
@@ -31,7 +32,18 @@ import platform.Foundation.arrayWithObject
 // through [PlainMap.of] is written to the same way. A Boolean that is the whole plain value, with no collection to hold
 // it, stays a Kotlin Boolean and reaches the SDK as Kotlin/Native's number.
 
-internal actual fun platformLeaf(value: Any): Any? = if (value is NSNull) null else value
+internal actual fun platformLeaf(value: Any): Any? = when (value) {
+    is NSNull -> null
+    is NSDecimalNumber -> value.toKotlinNumber()
+    else -> value
+}
+
+/**
+ * An `NSDecimalNumber`, which the iOS SDK can return for a number the server sent with many digits, and which Kotlin/Native
+ * does not map to a Kotlin number as it does a plain `NSNumber`: a [Long] for a whole number, as the Android SDK reads one,
+ * otherwise a [Double]. It is read from its decimal text, as `doubleValue` is not correctly rounded.
+ */
+private fun NSDecimalNumber.toKotlinNumber(): Number = stringValue.let { it.toLongOrNull() ?: it.toDouble() }
 
 internal actual fun toPlatformLeaf(value: Any?): Any? = value
 
```

**File**: `firebase-app/src/appleTest/kotlin/com/google/firebase/serialization/PlatformValuesTest.kt` (modified, +20/-0)
```diff
@@ -6,6 +6,7 @@ package com.google.firebase.serialization
 
 import kotlinx.cinterop.BetaInteropApi
 import kotlinx.serialization.Serializable
+import platform.Foundation.NSDecimalNumber
 import platform.Foundation.NSJSONSerialization
 import platform.Foundation.NSNull
 import platform.Foundation.NSString
@@ -57,6 +58,25 @@ class PlatformValuesTest {
         assertEquals("{\"nested\":{\"flags\":[true,null]},\"on\":true}", json(reused))
     }
 
+    // The iOS SDK can return a number the server sent with many digits as an NSDecimalNumber, which Kotlin/Native does
+    // not map to a Kotlin number.
+    @Test
+    fun readsDecimalNumbersAsNumbers() {
+        val stored = mapOf(
+            "int" to NSDecimalNumber("42"),
+            "long" to NSDecimalNumber("9007199254740993"),
+            "double" to NSDecimalNumber("0.029661016538739204"),
+            "float" to NSDecimalNumber("1.5"),
+        )
+        assertEquals(Numbers(42, 9_007_199_254_740_993, 0.029661016538739204, 1.5f), database.decodeFromPlainValue<Numbers>(stored))
+        assertEquals(Numbers(42, 9_007_199_254_740_993, 0.029661016538739204, 1.5f), firestore.decodeFromPlainValue<Numbers>(stored))
+        assertEquals(0.029661016538739204, database.decodeFromPlainValue<Double>(NSDecimalNumber("0.029661016538739204")))
+        assertEquals(
+            mapOf("int" to 42L, "long" to 9_007_199_254_740_993L, "double" to 0.029661016538739204, "float" to 1.5),
+            database.decodeFromPlainValue<Map<String, Any?>>(stored),
+        )
+    }
+
     @OptIn(BetaInteropApi::class)
     private fun json(value: Any?): String {
         val data = NSJSONSerialization.dataWithJSONObject(value!!, SORTED_KEYS, null)!!
```

**File**: `firebase-auth/src/appleMain/kotlin/com/google/firebase/auth/FirebaseAuth.apple.kt` (modified, +24/-5)
```diff
@@ -47,13 +47,17 @@ import kotlinx.cinterop.value
 import platform.Foundation.NSDate
 import platform.Foundation.NSError
 import platform.Foundation.NSString
+import platform.Foundation.NSRecursiveLock
 import platform.Foundation.NSURL
 import platform.Foundation.NSURLComponents
 import platform.Foundation.NSURLQueryItem
 import platform.Foundation.timeIntervalSince1970
 
 /** @property ios The underlying Firebase iOS SDK object. */
 public actual class FirebaseAuth internal constructor(public val ios: FIRAuth) {
+    // The instance is shared, and listeners are added and removed from whatever thread a collector runs on (#978), so
+    // the maps are only touched under this lock. It is recursive because a listener may add or remove listeners.
+    private val listenersLock = NSRecursiveLock()
     private val authStateListeners = mutableMapOf<AuthStateListener, FIRAuthStateDidChangeListenerHandle>()
     private val idTokenListeners = mutableMapOf<IdTokenListener, FIRIDTokenDidChangeListenerHandle>()
 
@@ -102,19 +106,23 @@ public actual class FirebaseAuth internal constructor(public val ios: FIRAuth) {
     public actual fun isSignInWithEmailLink(link: String): Boolean = ios.isSignInWithEmailLink(link)
 
     public actual fun addAuthStateListener(listener: AuthStateListener) {
-        authStateListeners.getOrPut(listener) { ios.addAuthStateDidChangeListener { _, _ -> listener.onAuthStateChanged(this) } }
+        listenersLock.withLock {
+            authStateListeners.getOrPut(listener) { ios.addAuthStateDidChangeListener { _, _ -> listener.onAuthStateChanged(this) } }
+        }
     }
 
     public actual fun removeAuthStateListener(listener: AuthStateListener) {
-        authStateListeners.remove(listener)?.let { ios.removeAuthStateDidChangeListener(it) }
+        listenersLock.withLock { authStateListeners.remove(listener) }?.let { ios.removeAuthStateDidChangeListener(it) }
     }
 
     public actual fun addIdTokenListener(listener: IdTokenListener) {
-        idTokenListeners.getOrPut(listener) { ios.addIDTokenDidChangeListener { _, _ -> listener.onIdTokenChanged(this) } }
+        listenersLock.withLock {
+            idTokenListeners.getOrPut(listener) { ios.addIDTokenDidChangeListener { _, _ -> listener.onIdTokenChanged(this) } }
+        }
     }
 
     public actual fun removeIdTokenListener(listener: IdTokenListener) {
-        idTokenListeners.remove(listener)?.let { ios.removeIDTokenDidChangeListener(it) }
+        listenersLock.withLock { idTokenListeners.remove(listener) }?.let { ios.removeIDTokenDidChangeListener(it) }
     }
 
     public actual fun applyActionCode(code: String): Task<Nothing?> = write(this) { ios.applyActionCode(code, it) }
@@ -194,14 +202,15 @@ public actual class FirebaseAuth internal constructor(public val ios: FIRAuth) {
     override fun toString(): String = "FirebaseAuth(app=${app.name})"
 
     public actual companion object {
+        private val instancesLock = NSRecursiveLock()
         private val instances = mutableMapOf<FIRAuth, FirebaseAuth>()
 
         public actual fun getInstance(): FirebaseAuth = wrap(FIRAuth.auth())
 
         public actual fun getInstance(app: FirebaseApp): FirebaseAuth = wrap(FIRAuth.authWithApp(app.ios as objcnames.classes.FIRApp))
 
         /** The instance of the iOS SDK's [auth]. */
-        internal fun wrap(auth: FIRAuth): FirebaseAuth = instances.getOrPut(auth) { FirebaseAuth(auth) }
+        internal fun wrap(auth: FIRAuth): FirebaseAuth = instancesLock.withLock { instances.getOrPut(auth) { FirebaseAuth(auth) } }
     }
 }
 
@@ -505,3 +514,13 @@ private fun queryItems(url: String): Map<String, String> = NSURLComponents(strin
     ?.mapNotNull { item -> item.value?.let { item.name to it } }
     ?.toMap()
     .orEmpty()
+
+/** Runs [block] holding this lock. */
+private inline fun <T> NSRecursiveLock.withLock(block: () -> T): T {
+    lock()
+    try {
+        return block()
+    } finally {
+        unlock()
+    }
+}
```

**File**: `firebase-auth/src/appleTest/kotlin/dev/gitlive/firebase/auth/AuthStateListenersTest.kt` (added, +47/-0)
```diff
@@ -0,0 +1,47 @@
+/*
+ * Copyright (c) 2026 GitLive Ltd.  Use of this source code is governed by the Apache 2.0 license.
+ */
+
+package dev.gitlive.firebase.auth
+
+import dev.gitlive.firebase.Firebase
+import dev.gitlive.firebase.FirebaseOptions
+import dev.gitlive.firebase.initialize
+import kotlinx.coroutines.Dispatchers
+import kotlinx.coroutines.async
+import kotlinx.coroutines.awaitAll
+import kotlinx.coroutines.runBlocking
+import kotlinx.coroutines.withTimeoutOrNull
+import kotlin.test.Test
+import kotlin.test.assertEquals
+import kotlin.time.Duration.Companion.milliseconds
+
+// #978: the Apple FirebaseAuth is shared, and collectors add and remove its listeners from several threads at once.
+// Needs no Firebase project, emulator or network.
+class AuthStateListenersTest {
+
+    @Test
+    fun collectAuthStateFromSeveralThreads() = runBlocking {
+        val options = FirebaseOptions(
+            applicationId = "1:123456789012:ios:0123456789abcdef012345",
+            apiKey = "A".repeat(39),
+            projectId = "auth-listeners",
+            gcmSenderId = "123456789012",
+        )
+        val auth = Firebase.auth(Firebase.initialize(context = null, options = options, name = "auth-listeners"))
+
+        var failures = 0
+        repeat(200) {
+            // Eight collectors start together and stop 5 ms later
+            failures += List(8) {
+                async(Dispatchers.Default) {
+                    runCatching {
+                        withTimeoutOrNull(5.milliseconds) { auth.authStateChanged.collect {} }
+                        withTimeoutOrNull(5.milliseconds) { auth.idTokenChanged.collect {} }
+                    }
+                }
+            }.awaitAll().count { it.isFailure }
+        }
+        assertEquals(0, failures)
+    }
+}
```

**File**: `firebase-common-internal/src/androidMain/kotlin/dev/gitlive/firebase/internal/_decoders.kt` (modified, +2/-0)
```diff
@@ -41,3 +41,5 @@ private fun FirebaseDecoderImpl.decodeAsMap(isNestedPolymorphic: Boolean): Compo
         }
     }
 }
+
+internal actual fun platformNumber(value: Any?): Any? = value
```

#### Recent Merged Pull Requests:
- **PR #984** (2026-12-25): 3.1: stop shipping the Firestore pipeline stand-ins' internals (#982), link FirebaseAnalyticsCore on Apple (#980) (@nbransby)
- **PR #979** (2026-12-23): 3.0.x fixes: restore the MutableData transaction API, fix Apple auth listeners (#978), missing properties (#971), NSDecimalNumber and analytics Longs (@nbransby)
- **PR #977** (2026-12-07): Merge v3.0.0 into master (@nbransby)
- **PR #976** (2026-12-07): Release 3.0.0 (@nbransby)
- **PR #975** (2026-12-07): Give firebase-crashlytics JVM, JS and Wasm targets and fix the messaging JS import (@nbransby)
- **PR #974** (2026-12-08): Add the Kotlin Multiplatform port of the Notes sample and run it on every platform (@nbransby)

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

## X. 3.0.x fixes: restore the MutableData transaction API, fix Apple auth listeners, 

**RULE**:
When implementing operations in `firebase-analytics/src/androidSdkCompatTest/kotlin/dev/gitlive/firebase/analytics/AndroidSdkSourceCompatTest.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GitLiveApp/firebase-kotlin-sdk. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `163088f4`: 3.0.x fixes: restore the MutableData transaction API, fix Apple auth listeners, missing properties, NSDecimalNumber and analytics Longs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `firebase-analytics/src/androidSdkCompatTest/kotlin/dev/gitlive/firebase/analytics/AndroidSdkSourceCompatTest.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
import com.google.firebase.FirebaseException
import kotlin.test.assertIs
        // A session ID needs the analytics service running: the iOS SDK reports "Analytics uninitialized" in a test bundle
        // set up with placeholder options, which reaches Kotlin as a FirebaseException, as on Android
        runCatching { analytics.getSessionId().await() }.exceptionOrNull()?.let { assertIs<FirebaseException>(it, it.toString()) }
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
        analytics.getSessionId().await()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `163088f4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
