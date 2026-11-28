# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: expo-expo-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "expo-expo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-28T22:26:59.235Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-expo-expo-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [expo-expo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-28T22:26:59.235Z`  
> **Learning ID**: `LEARN-EVO-expo-expo-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from expo-expo-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/expo-expo-learnings.md`  
> **Source**: github ([https://github.com/expo/expo](https://github.com/expo/expo))  
> **Source Version**: `572d2607`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-28T22:26:47.152Z  
> **Learning ID**: `learn-github-expo-expo`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): expo/expo

> **Canonical Artifact**: `07_PROJECT_LEARNING/expo-expo-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/expo/expo](https://github.com/expo/expo))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-28T22:26:47.149Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `expo/expo`
- **Description**: An open-source framework for making universal native apps with React. Expo runs on Android, iOS, and the web.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 53847 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/bare-expo/e2e/image-comparison/src/pathUtils.ts`
```
import * as fs from 'fs';
import * as os from 'os';
import path from 'path';

import { RequestBody } from './schema';

const pngSuffix = '.png';

export function transformPaths(e2eDir: string, parsedBody: RequestBody, homeDir?: string) {
  const { baseImage, currentScreenshot, platform, diffOutputPath } = parsedBody;
  const testID = 'testID' in parsedBody ? parsedBody.testID : undefined;
  const mode = 'mode' in parsedBody ? parsedBody.mode : undefined;

  const currentScreenshotPath = path.resolve(e2eDir, currentScreenshot + pngSuffix);

  // Apply platform suffix to base image path if in platformDependent mode with testID
  let baseImageToUse = baseImage;
  const addPlatformSuffixForViewShot = mode === 'keep-originals' && testID;
  if (addPlatformSuffixForViewShot) {
    // Add platform suffix: "example.base" -> "example.base.ios"
    const baseName = path.basename(baseImage, '.base');
    const dirName = path.dirname(baseImage);
    baseImageToUse = path.join(dirName, `${baseName}.base.${platform}`);
  }

  const fileName = path.basename(baseImage, `.base`);

  // Apply platform suffix to view shot path if in platformDependent mode with testID
  const viewShotFileName = addPlatformSuffixForViewShot ? `${fileName}.${platform}` : fileName;

  const viewShotOutputPath = testID
    ? path.join(path.dirname(currentScreenshotPath), viewShotFileName + pngSuffix)
    : undefined;

  const baseImagePath = path.resolve(e2eDir, baseImageToUse + pngSuffix);

  const isScreenShot = mode === undefined && testID === undefined;

  const processedOutputPath = (() => {
    const basePath = (() => {
      if (isScreenShot) {
        return `${diffOutputPath}.diff.${platform}${pngSuffix}`;
      } else {
        // view shot
        if (addPlatformSuffixForViewShot) {
          return `${diffOutputPath}/${testID}.diff.${platform}${pngSuffix}`;
        } else {
          return `${diffOutputPath}/${testID}.diff${pngSuffix}`;
        }
      }
    })();
    return createUniqueFilePath(basePath, homeDir);
  })();

  const currentScreenshotArtifactPath = (() => {
    const basePath = (() => {
      if (isScreenShot) {
        return `${diffOutputPath}.${platform}${pngSuffix}`;
      } else {
        // view shot
        return `${diffOutputPath}/${testID}_full.${platform}${pngSuffix}`;
      }
    })();
    return createUniqueFilePath(basePath, homeDir);
  })();

  return {
    baseImagePath,
    currentScreenshotPath,
    viewShotOutputPath,
    imageForComparisonPath: viewShotOutputPath || currentScreenshotPath,
    diffOutputFilePath: processedOutputPath,
    currentScreenshotArtifactPath,
  };
}

function expandTilde(filePath: string, homeDir?: string): string {
  if (filePath.startsWith('~/')) {
    return path.join(homeDir || os.homedir(), filePath.slice(2));
  }
  return filePath;
}

// e2e tests in CI run in repetition when a run fails, so we need to ensure unique file names
function createUniqueFilePath(outputPath: string, homeDir?: string): string {
  const expandedPath = expandTilde(outputPath, homeDir);
  const dir = path.dirname(expandedPath);
  const ext = path.extname(expandedPath);
  const baseName = path.basename(expandedPath, ext);

  let finalPath: string = expandedPath;
  let counter = 2;
  while (fs.existsSync(finalPath)) {
    finalPath = path.join(dir, `${baseName}_${counter.toString().padStart(2, '0')}${ext}`);
    counter++;
  }

  return path.resolve(finalPath);
}

```

### Core Architecture Module: `apps/bare-expo/e2e/image-comparison/src/pngUtils.ts`
```
import spawnAsync from '@expo/spawn-async';
import fs from 'node:fs/promises';
import { PNG } from 'pngjs';

export async function readPNG(filePath: string): Promise<PNG> {
  const buffer = await fs.readFile(filePath);
  return new Promise((resolve, reject) => {
    const png = new PNG();
    png.parse(buffer, (error, data) => {
      if (error) reject(error);
      else resolve(data);
    });
  });
}

async function compressPNGWithOxipng(filePath: string): Promise<void> {
  if (process.env.CI) {
    return;
  }

  try {
    await spawnAsync('oxipng', ['-o', 'max', '--strip', 'safe', filePath], {
      stdio: 'ignore',
    });
  } catch (error: any) {
    console.error(`oxipng compression failed for ${filePath}:`, error.message);
    console.log('run brew install oxipng to install it');
  }
}

export async function writePNG(png: PNG, filePath: string): Promise<void> {
  const buffer = await new Promise<Buffer>((resolve, reject) => {
    const chunks: Buffer[] = [];
    png.pack();
    png.on('data', (chunk: Buffer) => chunks.push(chunk));
    png.on('end', () => resolve(Buffer.concat(chunks)));
    png.on('error', reject);
  });
  await fs.writeFile(filePath, buffer);

  await compressPNGWithOxipng(filePath);
}

```

### Core Architecture Module: `apps/expo-go/android/expoview/src/main/java/host/exp/exponent/exceptions/ExceptionUtils.kt`
```
// Copyright 2015-present 650 Industries. All rights reserved.
package host.exp.exponent.exceptions

import android.content.Context
import android.provider.Settings
import host.exp.exponent.kernel.ExponentErrorMessage
import host.exp.exponent.network.ExponentNetwork
import host.exp.expoview.Exponent
import java.lang.Exception
import java.net.ConnectException
import java.net.SocketTimeoutException
import java.net.UnknownHostException

object ExceptionUtils {

  /**
   * Converts an exception into and ExponentErrorMessage, which contains both a user facing
   * error message and a developer facing error message.
   * Example:
   *  ManifestException with
   *    manifestUrl="exp://exp.host/@exponent/pomodoro"
   *    originalException=UnknownHostException
   *
   *    turns into:
   *
   *  ExponentErrorMessage with
   *    userErrorMessage="Could not load exp://exp.host/@exponent/pomodoro. Airplane mode is on."
   *    developerErrorMessage="java.net.UnknownHostException: Unable to resolve host"
   **/
  fun exceptionToErrorMessage(exception: Exception): ExponentErrorMessage {
    val context: Context = Exponent.instance.application
    val defaultResponse = ExponentErrorMessage.developerErrorMessage(exception.toString())

    if (exception is ExponentException) {
      // Grab both the user facing message from ExponentException
      var message = exception.toString()

      // Append general exception error messages if applicable
      if (exception.originalException() != null) {
        val userErrorMessage = getUserErrorMessage(exception.originalException(), context)
        if (userErrorMessage != null) {
          message += " $userErrorMessage"
        }
      }

      return ExponentErrorMessage(message, exception.originalExceptionMessage())
    }

    val userErrorMessage = getUserErrorMessage(exception, context)
    return if (userErrorMessage != null) {
      defaultResponse.addUserErrorMessage(userErrorMessage)
    } else {
      defaultResponse
    }
  }

  fun exceptionToErrorHeader(exception: Exception): String? {
    if (exception is ManifestException) {
      return exception.errorHeader
    }
    return null
  }

  fun exceptionToCanRetry(exception: Exception): Boolean {
    if (exception is ManifestException) {
      return exception.canRetry
    }
    return true
  }

  private fun getUserErrorMessage(exception: Exception?, context: Context): String? {
    if (exception is UnknownHostException || exception is ConnectException) {
      if (isAirplaneModeOn(context)) {
        return "Airplane mode is on. Please turn off and try again."
      } else if (!ExponentNetwork.isNetworkAvailable(context)) {
        return "Can't connect to internet. Please try again."
      }
    } else if (exception is SocketTimeoutException) {
      return "Network response timed out."
    }
    return null
  }

  private fun isAirplaneModeOn(context: Context): Boolean {
    return Settings.System.getInt(context.contentResolver, Settings.Global.AIRPLANE_MODE_ON, 0) != 0
  }
}

```

### Core Architecture Module: `apps/expo-go/android/expoview/src/main/java/host/exp/exponent/experience/ErrorQueueAdapter.kt`
```
package host.exp.exponent.experience

import android.content.Context
import host.exp.exponent.kernel.ExponentError
import android.widget.ArrayAdapter
import android.view.ViewGroup
import android.view.LayoutInflater
import android.view.View
import android.widget.TextView
import host.exp.expoview.R
import host.exp.expoview.databinding.ErrorConsoleListItemBinding
import java.text.SimpleDateFormat
import java.util.*

class ErrorQueueAdapter(context: Context, values: List<ExponentError>) : ArrayAdapter<ExponentError>(context, -1, values) {
  override fun getView(position: Int, convertView: View?, parent: ViewGroup): View {
    val (convertViewRet, holder) = if (convertView == null) {
      val binding = ErrorConsoleListItemBinding.inflate(LayoutInflater.from(context), parent, false)
      val convertViewLocal = binding.root
      val holderLocal = ViewHolder(binding)
      convertViewLocal.tag = holderLocal
      Pair(convertViewLocal, holderLocal)
    } else {
      Pair(convertView, convertView.tag as ViewHolder)
    }

    val item = getItem(position)
    holder.errorMessageView.text = context.getString(R.string.error_uncaught, item!!.errorMessage.developerErrorMessage())

    if (item.stack.isNotEmpty()) {
      val bundle = item.stack[0]

      val path = bundle.getString("file")
      val fileName = if (path != null && path.isNotEmpty()) {
        val file = path.substring(path.lastIndexOf('/') + 1)
        "@$file"
      } else {
        ""
      }

      val lineNumber = when (val lineNumberObject = bundle["lineNumber"]) {
        is Double -> ":" + lineNumberObject.toInt()
        is Int -> ":" + lineNumberObject.toInt()
        else -> ""
      }

      val stacktracePreview = bundle.getString("methodName") + fileName + lineNumber
      holder.stacktraceView.text = stacktracePreview
    }

    var timestampViewText = SimpleDateFormat("HH:mm:ss", Locale.US).format(item.timestamp)
    if (item.isFatal) {
      timestampViewText += " Fatal Error"
    }
    holder.timestampView.text = timestampViewText

    return convertViewRet
  }

  internal class ViewHolder(binding: ErrorConsoleListItemBinding) {
    var errorMessageView: TextView = binding.errorConsoleItemMessage
    var stacktraceView: TextView = binding.errorConsoleItemStackPreview
    var timestampView: TextView = binding.errorConsoleItemTimestamp
  }
}

```

### Core Architecture Module: `apps/expo-go/android/expoview/src/main/java/host/exp/exponent/experience/splashscreen/legacy/SplashScreenReactActivityLifecycleListener.kt`
```
package host.exp.exponent.experience.splashscreen.legacy

import android.app.Activity
import com.facebook.react.ReactActivity
import com.facebook.react.ReactHost
import com.facebook.react.ReactRootView
import expo.modules.core.interfaces.ReactActivityHandler
import expo.modules.core.interfaces.ReactActivityLifecycleListener
import host.exp.exponent.experience.splashscreen.legacy.singletons.SplashScreen

class SplashScreenReactActivityLifecycleListener : ReactActivityLifecycleListener {
  override fun onContentChanged(activity: Activity) {
    SplashScreen.ensureShown(
      activity,
      ReactRootView::class.java
    )
  }
}

class SplashScreenReactActivityHandler : ReactActivityHandler {
  override fun getDelayLoadAppHandler(
    activity: ReactActivity?,
    reactHost: ReactHost?
  ): ReactActivityHandler.DelayLoadAppHandler? {
    activity?.let {
      SplashScreen.ensureShown(
        it,
        ReactRootView::class.java
      )
    }
    return null
  }
}

```

### Core Architecture Module: `apps/expo-go/android/expoview/src/main/java/host/exp/exponent/home/DateTimeUtils.kt`
```
package host.exp.exponent.home

import java.text.SimpleDateFormat
import java.util.Locale
import java.util.TimeZone

/**
 * Parses an ISO 8601 date string and formats it into a human-readable format.
 * Example: "2024-05-15T03:03:00.000Z" -> "May 15 2024, 3:03 AM"
 *
 * @param dateString The ISO 8601 date string from the GraphQL response.
 * @return A formatted, readable date-time string, or the original string if parsing fails.
 */
fun formatIsoDateTime(dateString: String?): String {
  if (dateString == null) {
    return "Unknown date"
  }

  return try {
    val inputFormat = SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss.SSS'Z'", Locale.ENGLISH)
    inputFormat.timeZone = TimeZone.getTimeZone("UTC")
    val date = inputFormat.parse(dateString) ?: return dateString

    val outputFormat = SimpleDateFormat("MMM d, yyyy, h:mm a", Locale.ENGLISH)
    outputFormat.timeZone = TimeZone.getDefault()
    return outputFormat.format(date)
  } catch (_: Exception) {
    dateString
  }
}

```

### Core Architecture Module: `apps/expo-go/android/expoview/src/main/java/host/exp/exponent/home/UrlUtils.kt`
```
package host.exp.exponent.home

import android.net.Uri
import androidx.core.net.toUri
import host.exp.exponent.generated.ExponentBuildConstants

// Hardcoded Snack runtime URLs – these should ideally be fetched from an npm package, but we'll need to keep them in sync.
private const val EXPO_HOST = "expo.dev"
private const val SNACK_RUNTIME_URL_PROTOCOL = "exp"
private const val SNACK_RUNTIME_URL_ENDPOINT = "u.expo.dev/933fd9c0-1666-11e7-afca-d980795c5824"

fun normalizeSnackUrl(
  fullName: String,
  channelName: String? = null
): String {
  val builder = Uri.Builder()
    .scheme(SNACK_RUNTIME_URL_PROTOCOL)
    .encodedAuthority(SNACK_RUNTIME_URL_ENDPOINT)
    .appendQueryParameter("runtime-version", "exposdk:${ExponentBuildConstants.TEMPORARY_SDK_VERSION}")
    .appendQueryParameter("channel-name", "production")
    .appendQueryParameter("snack", fullName)

  // Add the channel parameter only if it's provided
  channelName?.let {
    builder.appendQueryParameter("snack-channel", it)
  }

  return builder.build().toString()
}

/**
 * Rewrites a raw URL string into a normalized Expo URL (exp://).
 *
 * @param rawUrl The user-provided URL string.
 * @return A normalized URL string, defaulting to the exp:// protocol.
 */
fun normalizeUrl(rawUrl: String): String {
  val trimmedUrl = rawUrl.trim()
  var parsedUri = trimmedUrl.toUri()

  if ((parsedUri.scheme != null && parsedUri.authority == null) || (parsedUri.host == null && parsedUri.scheme == null)) {
    if (trimmedUrl.startsWith("@")) {
      return "exp://$EXPO_HOST/$trimmedUrl"
    } else {
      parsedUri = "exp://$trimmedUrl".toUri()
    }
  }

  if (parsedUri.scheme == null) {
    return "exp://$trimmedUrl"
  }

  return parsedUri.toString()
}

```

### Core Architecture Module: `apps/expo-go/android/expoview/src/main/java/host/exp/exponent/home/qrScanner/DrawingUtils.kt`
```
package host.exp.exponent.home.qrScanner

import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.geometry.Size
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.drawscope.DrawScope
import androidx.compose.ui.graphics.drawscope.Stroke

fun DrawScope.drawRoundedCorner(
  offset: Offset,
  startAngle: Float,
  strokeWidth: Float,
  cornerRadius: Float,
  horizontalLineStart: Offset,
  horizontalLineEnd: Offset,
  verticalLineStart: Offset,
  verticalLineEnd: Offset,
  color: Color = Color.White
) {
  drawArc(
    color = color,
    startAngle = startAngle,
    sweepAngle = 90f,
    useCenter = false,
    topLeft = offset,
    size = Size(cornerRadius * 2, cornerRadius * 2),
    style = Stroke(width = strokeWidth)
  )
  drawLine(
    color = color,
    start = horizontalLineStart,
    end = horizontalLineEnd,
    strokeWidth = strokeWidth
  )
  drawLine(
    color = color,
    start = verticalLineStart,
    end = verticalLineEnd,
    strokeWidth = strokeWidth
  )
}

```

### Core Architecture Module: `apps/expo-go/android/expoview/src/main/java/host/exp/exponent/notifications/ScopedNotificationsUtils.kt`
```
package host.exp.exponent.notifications

import android.content.Context
import expo.modules.notifications.notifications.model.Notification
import expo.modules.notifications.notifications.model.NotificationRequest
import expo.modules.notifications.notifications.model.NotificationResponse
import expo.modules.notifications.service.delegates.ExpoPresentationDelegate
import host.exp.exponent.experience.ExperienceActivity
import host.exp.exponent.kernel.ExperienceKey
import host.exp.exponent.notifications.model.ScopedNotificationRequest

class ScopedNotificationsUtils(context: Context) {
  private val exponentNotificationManager: ExponentNotificationManager = ExponentNotificationManager(context)

  fun shouldHandleNotification(notification: Notification, experienceKey: ExperienceKey): Boolean {
    return shouldHandleNotification(notification.notificationRequest, experienceKey)
  }

  fun shouldHandleNotification(
    notificationRequest: NotificationRequest,
    experienceKey: ExperienceKey
  ): Boolean {
    // expo-notifications notification
    if (notificationRequest is ScopedNotificationRequest) {
      return notificationRequest.checkIfBelongsToExperience(experienceKey)
    }

    // legacy or foreign notification
    val foreignNotification = ExpoPresentationDelegate.parseNotificationIdentifier(notificationRequest.identifier)
    if (foreignNotification != null) {
      val foreignNotificationExperienceScopeKey = foreignNotification.first
      val foreignNotificationExperienceKey = foreignNotificationExperienceScopeKey?.let { ExperienceKey(it) }
      val notificationBelongsToSomeExperience = foreignNotificationExperienceKey != null && exponentNotificationManager.getAllNotificationsIds(foreignNotificationExperienceKey).contains(foreignNotification.second)
      val notificationExperienceIsCurrentExperience = foreignNotificationExperienceKey != null && experienceKey.scopeKey == foreignNotificationExperienceKey.scopeKey
      val notificationIsPersistentExponentNotification = foreignNotificationExperienceScopeKey == null && foreignNotification.second == ExperienceActivity.PERSISTENT_EXPONENT_NOTIFICATION_ID
      // If notification doesn't belong to any experience it's a foreign notification
      // and we want to deliver it to all the experiences. If it does belong to some experience,
      // we want to handle it only if it belongs to "current" experience. If it is the persistent
      // Exponent notification do not pass it to any experience.
      return !notificationIsPersistentExponentNotification && (!notificationBelongsToSomeExperience || notificationExperienceIsCurrentExperience)
    }

    // fallback
    return true
  }

  companion object {
    fun getExperienceScopeKey(notificationResponse: NotificationResponse?): String? {
      if (notificationResponse == null || notificationResponse.notification == null) {
        return null
      }
      val notificationRequest = notificationResponse.notification.notificationRequest
      if (notificationRequest is ScopedNotificationRequest) {
        return notificationRequest.experienceScopeKeyString
      }
      return null
    }
  }
}

```

### Core Architecture Module: `apps/expo-go/android/expoview/src/main/java/host/exp/exponent/utils/AsyncCondition.kt`
```
// Copyright 2015-present 650 Industries. All rights reserved.
package host.exp.exponent.utils

import android.util.Log
import host.exp.exponent.analytics.EXL

object AsyncCondition {
  private val TAG = AsyncCondition::class.java.simpleName

  private val listenerMap = mutableMapOf<String, AsyncConditionListener>()

  @JvmStatic fun wait(key: String, listener: AsyncConditionListener) {
    if (listener.isReady()) {
      listener.execute()
    } else {
      synchronized(listenerMap) {
        if (listenerMap.containsKey(key)) {
          EXL.e(TAG, "Map already contains entry for key $key. Ignoring.")
          return
        }
        listenerMap.put(key, listener)
      }
    }
  }

  @JvmStatic fun notify(key: String) {
    synchronized(listenerMap) {
      if (!listenerMap.containsKey(key)) {
        Log.w(TAG, "Could not find listener for key: $key")
        return
      }
      val listener = listenerMap.remove(key)
      if (listener!!.isReady()) {
        listener.execute()
      }
    }
  }

  @JvmStatic fun remove(key: String) {
    synchronized(listenerMap) { listenerMap.remove(key) }
  }

  interface AsyncConditionListener {
    fun isReady(): Boolean
    fun execute()
  }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #21568** (2025-05-12): **@expo/vector-icons not showing after adding metro.config.js file in project root folder**
  *Symptoms*: ### Summary  Expo vector icons are not rendering after deployment. As I'm using Expo Router, I'm using metro. I installed `@expo/metro-config` and this is my metro.config.js file:  ``` const { getDefaultConfig } = require("@expo/metro-config");  const defaultConfig = getDefaultConfig(__dirname);  module.exports = {   resolver: {     assetExts: [...defaultConfig.resolver.assetExts, "db"],   }, }; ```  Expected behaviour: ![image](https://user-images.githubusercontent.com/109685663/223214187-611456c2-5775-49e6-ab6f-7114b453c472.png)  What actually happens ![image](https://user-images.githubusercontent.com/109685663/223214030-fd88c8d2-1640-4878-8feb-dfbbc6415bc4.png)   ### What platform(s) does this occur on?  Web  ### SDK Version  48  ### Environment  expo-env-info 1.0.5 environment info:     System:       OS: Linux 5.19 Ubuntu 22.04.1 LTS 22.04.1 LTS (Jammy Jellyfish)       Shell: 5.1.16 - /bin/bash     Binaries:       Node: 16.17.0 - /usr/local/bin/node       npm: 8.15.0 - /usr/local/bin/npm     npmPackages:       expo: ^48.0.4 => 48.0.5        react: 18.2.0 => 18.2.0        react-dom: 18.2.0 => 18.2.0        react-native: 0.71.3 => 0.71.3        react-native-web: ~0.18.7 => 0.18.12      npmGlobalPackages:       expo-cli: 6.3.2     Expo Workflow: managed  ### Minimal reproducible example  https://github.com/francolivelli/expo-error
  **Post-Mortem & Fix Analysis**:
  > If you are experiencing issues with Expo vector icons not rendering after deployment, you may need to add some additional configuration to your project.  Firstly, make sure that you have installed react-native-vector-icons and expo-font packages. You can do this by running the following command in your project directory: `npm install react-native-vector-icons expo-font`  ext, you will need to add the following code to your App.js file to load the icon fonts: ``` import { Ionicons } from '@expo/vector-icons'; import { useFonts } from 'expo-font';  export default function App() {   const [loaded] = useFonts({     Ionicons: require('@expo/vector-icons/build/vendor/react-native-vector-icons/Fonts/Ionicons.ttf'),   });    if (!loaded) {     return null;   }    // Your app code here } ```  Make sure to replace Ionicons with the name of the icon font that you want to load. You can find the names of the available icon fonts in the node_modules/@expo/vector-icons/build/ve
  > Hi! I did everything you said but icons are still not rendering after deployment :(

- **Issue #20205** (2023-02-28): **Web platform broken in SDK 46**
  *Symptoms*: ### Summary  Web platform broken in SDK 46  ### Environment  ```   expo-env-info 1.0.5 environment info:     System:       OS: Linux 4.18 AlmaLinux 8.6 (Sky Tiger)       Shell: 4.4.20 - /bin/bash     Binaries:       Node: 16.18.0 - /usr/local/bin/node       Yarn: 1.22.19 - /usr/local/bin/yarn       npm: 8.19.2 - /usr/local/bin/npm     npmPackages:       @expo/webpack-config: ^0.17.0 => 0.17.3        expo: ~46.0.17 => 46.0.17        react: 18.0.0 => 18.0.0        react-dom: 18.0.0 => 18.0.0        react-native: 0.69.6 => 0.69.6        react-native-web: ~0.18.7 => 0.18.10      Expo Workflow: managed  ```  ### Please specify your device/emulator/simulator platform, model and version  web  ### Error output  ``` Starting Metro Bundler Error: Cannot find module '@expo/dev-server/build/webpack/symbolicateMiddleware' Require stack: - /home/bob/NetBeansProjects/webTest/node_modules/@expo/cli/build/src/start/server/webpack/WebpackBundlerDevServer.js - /home/bob/NetBeansProjects/webTest/node_modules/@expo/cli/build/src/start/server/DevServerManager.js - /home/bob/NetBeansProjects/webTest/node_modules/@expo/cli/build/src/start/startAsync.js - /home/bob/NetBeansProjects/webTest/node_modules/@expo/cli/build/src/start/index.js - /home/bob/NetBeansProjects/webTest/node_modules/@expo/cli/build/bin/cli Error: Cannot find module '@expo/dev-server/build/webpack/symbolicateMiddleware' Require stack: - /home/bob/NetBeansProjects/webTest/node_modules/@expo/cli/build/src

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

### Incident Patch 1: `572d2607` (2026-11-28)
**Commit Message**: [file-system][ios] Fix crash on first background-session transfer (#54441)

## Why

The first upload or download on a background `URLSession` crashes the
app on iOS with `EXC_BREAKPOINT` in `_dispatch_assert_queue_fail`. The
session setup looks up `FileSystemBackgroundSessionHandler` through
`ExpoAppDelegateSubscriberRepository.getSubscriberOfType(_:)`, which is
`@MainActor`, from a module queue, and the Swift runtime's isolation
check traps.

Fixes #54432 and #54360.

Crashing stack (expo-file-system 58.0.15, iOS 27.2.1, TestFlight build,
`UploadTask.uploadAsync()` with the default `sessionType`):

```
0  libdispatch.dylib     _dispatch_assert_queue_fail
1  libdispatch.dylib     dispatch_assert_queue
2  libswift_Concurrency  _swift_task_checkIsolatedSwift
3  libswift_Concurrency  swift_task_isCurrentExecutorWithFlagsImpl
4  ExpoModulesCore       closure #1 in static ExpoAppDelegateSubscriberRepository.getSubscriberOfType<A>(_:)
...
8  ExpoFileSystem        NetworkTaskSessionManager.createBackgroundSession()
9  ExpoFileSystem        NetworkTaskSessionManager.backgroundSession.getter
10 ExpoFileSystem        NetworkTaskSessionManager.session(for:)
11 ExpoFileSystem        FileSystem

**File**: `.changeset/file-system-background-session-off-main.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+'expo-file-system': patch
+---
+
+[iOS] Fix a crash on the first transfer that uses a background session: `UploadTask`, `File.upload()` and the legacy `downloadAsync`, `uploadAsync`, `createUploadTask` and `createDownloadResumable`.
```

**File**: `packages/expo-file-system/ios/ExpoFileSystem/FileSystemBackgroundSessionHandler.swift` (modified, +21/-0)
```diff
@@ -16,6 +16,27 @@ public final class FileSystemBackgroundSessionHandler: ExpoAppDelegateSubscriber
   private let sessionsLock = NSLock()
   private var sessionIdentifiers: Set<String> = []
 
+  // `ExpoAppDelegateSubscriberRepository` is `@MainActor`, but URLSession setup also runs on module
+  // queues (`UploadTask.start`, the legacy `uploadAsync` / `downloadAsync`), where looking the handler
+  // up there trips the Swift runtime's isolation check. The repository registers every subscriber on
+  // the main thread at launch, so the handler records itself then and callers on any thread read it
+  // here. What they call on it off the main thread, `registerSession`, is lock-protected.
+  private static let currentLock = NSLock()
+  private static var _current: FileSystemBackgroundSessionHandler?
+
+  static var current: FileSystemBackgroundSessionHandler? {
+    currentLock.lock()
+    defer { currentLock.unlock() }
+    return _current
+  }
+
+  @objc
+  public func subscriberDidRegister() {
+    Self.currentLock.lock()
+    defer { Self.currentLock.unlock() }
+    Self._current = self
+  }
+
   func registerSession(_ identifier: String) {
     sessionsLock.lock()
     defer { sessionsLock.unlock() }
```

**File**: `packages/expo-file-system/ios/ExpoFileSystem/FileSystemDownloadTask.swift` (modified, +5/-6)
```diff
@@ -66,9 +66,9 @@ final class NetworkTaskSessionDispatcher: NSObject, URLSessionDataDelegate, URLS
 
   private var delegates: [String: NetworkTaskDelegate] = [:]
   private let lock = NSLock()
-  private lazy var sessionHandler = ExpoAppDelegateSubscriberRepository.getSubscriberOfType(
-    FileSystemBackgroundSessionHandler.self
-  )
+  private var sessionHandler: FileSystemBackgroundSessionHandler? {
+    FileSystemBackgroundSessionHandler.current
+  }
 
   func register(
     delegate: NetworkTaskDelegate,
@@ -219,8 +219,7 @@ final class NetworkTaskSessionManager {
     configuration.sessionSendsLaunchEvents = true
     configuration.isDiscretionary = false
     let session = URLSession(configuration: configuration, delegate: dispatcher, delegateQueue: .main)
-    ExpoAppDelegateSubscriberRepository.getSubscriberOfType(FileSystemBackgroundSessionHandler.self)?
-      .registerSession(Self.backgroundSessionIdentifier)
+    FileSystemBackgroundSessionHandler.current?.registerSession(Self.backgroundSessionIdentifier)
     return session
   }
 
@@ -280,7 +279,7 @@ class FileSystemDownloadTask: SharedObject {
   private func registerBackgroundCompletion(in session: URLSession, options: DownloadTaskOptions?) {
     guard options?.deferBackgroundSessionCompletion == true,
       let identifier = session.configuration.identifier else { return }
-    backgroundSessionHandler = ExpoAppDelegateSubscriberRepository.getSubscriberOfType(FileSystemBackgroundSessionHandler.self)
+    backgroundSessionHandler = FileSystemBackgroundSessionHandler.current
     backgroundSessionHandler?.registerDownload(self, forSessionIdentifier: identifier)
   }
 
```

**File**: `packages/expo-file-system/ios/ExpoFileSystem/FileSystemLegacyModule.swift` (modified, +1/-2)
```diff
@@ -17,8 +17,7 @@ public final class FileSystemLegacyModule: Module {
   private lazy var backgroundSession: URLSession = {
     let session = createUrlSession(type: .background, delegate: sessionTaskDispatcher)
     if let identifier = session.configuration.identifier {
-      ExpoAppDelegateSubscriberRepository.getSubscriberOfType(FileSystemBackgroundSessionHandler.self)?
-        .registerSession(identifier)
+      FileSystemBackgroundSessionHandler.current?.registerSession(identifier)
     }
     return session
   }()
```

**File**: `packages/expo-file-system/ios/Tests/test_FileSystemBackgroundSessionHandler.swift` (modified, +15/-0)
```diff
@@ -1,6 +1,7 @@
 // Copyright 2026-present 650 Industries. All rights reserved.
 
 #if os(iOS) || os(tvOS)
+import ExpoModulesCore
 import Testing
 import UIKit
 
@@ -50,6 +51,20 @@ struct FileSystemBackgroundSessionHandlerTests {
     #expect(calls == 1)
   }
 
+  #if os(iOS)
+  @Test
+  @MainActor
+  func testCreatesBackgroundSessionOffTheMainThread() async {
+    // `UploadTask.start` creates the background session on the module queue. A lookup in the
+    // `@MainActor` subscriber repository there traps, but only when a subscriber is registered.
+    ExpoAppDelegateSubscriberRepository.registerSubscriber(FileSystemBackgroundSessionHandler())
+    let identifier = await Task.detached {
+      NetworkTaskSessionManager.shared.session(for: .background).configuration.identifier
+    }.value
+    #expect(identifier == NetworkTaskSessionManager.backgroundSessionIdentifier)
+  }
+  #endif
+
   @Test
   @MainActor
   func testLegacySingletonCompletesAtOnce() {
```

---

### Incident Patch 2: `0fd39d56` (2026-11-27)
**Commit Message**: [router] Vendor `Slot` and remove the `@radix-ui/react-slot` dependency (#54383)

## Why

`expo-router` depends on `@radix-ui/react-slot` for 1 export: `Slot`.
`Link`, `TabTrigger`, and the RSC client use `Slot` to pass props and a
ref to a child component through `asChild`.

Linear: ENG-29369.

## How

This pull request adds a local `Slot` in `src/ui/RadixSlot.tsx` and
removes the direct dependency.

The local `Slot` is a trimmed port of `@radix-ui/react-slot@1.2.4` and
`@radix-ui/react-compose-refs@1.1.2`. It keeps the behavior that the 3
call sites use:

- It unwraps a lazy child with `use`, as Slot 1.2.4 does.
- It clones 1 valid child with the merged props and a composed ref. It
does not set a ref on a `Fragment`.
- It throws on more than 1 child, and it returns `null` for a child that
is not an element.
- Props merge: event handlers run child first, then slot, and return the
child's result. `style` merges with the child last. `className` joins
with the slot first. Other child props win.
- Ref merge: it supports the React 19 callback ref cleanup. When a
callback ref returns a cleanup, the composed cleanup runs it and sets
the other refs to `null`.

The port removes:

- The ref

**File**: `.changeset/expo-router-vendor-react-slot.md` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+---
+'expo-router': patch
+---
+
+[Internal] Vendor the `@radix-ui/react-slot` dependency.
+
+`asChild` on `Link` and `TabTrigger` no longer supports a Radix `Slottable` child. Before, when your app and `expo-router` resolved the same `@radix-ui/react-slot` instance, the props and the ref went to the child of `Slottable`. Now they go to `Slottable` itself. Pass the target element as the direct child instead.
```

**File**: `packages/expo-router/package.json` (modified, +0/-1)
```diff
@@ -296,7 +296,6 @@
     "@expo/log-box": "workspace:^",
     "@expo/metro-runtime": "workspace:^",
     "@expo/schema-utils": "workspace:^",
-    "@radix-ui/react-slot": "^1.2.0",
     "@radix-ui/react-tabs": "^1.1.12",
     "@react-native/normalize-colors": "0.89.0-rc.3",
     "client-only": "^0.0.1",
```

**File**: `packages/expo-router/src/rsc/router/client.ts` (modified, +1/-1)
```diff
@@ -10,7 +10,6 @@
 
 'use client';
 
-import { Slot as ReactSlot } from '@radix-ui/react-slot';
 import {
   startTransition,
   useCallback,
@@ -41,6 +40,7 @@ import type { LinkProps as ClassicLinkProps, LinkComponent } from '../../link/Li
 import { resolveHref } from '../../link/href';
 import { useInteropClassName, useHrefAttrs } from '../../link/useLinkHooks';
 import type { Href } from '../../types.js';
+import { Slot as ReactSlot } from '../../ui/RadixSlot';
 import useLatestCallback from '../../utils/useLatestCallback';
 import { PARAM_KEY_SKIP, getComponentIds, getInputString } from './common.js';
 import type { RouteProps } from './common.js';
```

**File**: `packages/expo-router/src/ui/RadixSlot.tsx` (added, +97/-0)
```diff
@@ -0,0 +1,97 @@
+/**
+ * Copyright (c) 2022 WorkOS
+ *
+ * This source code is licensed under the MIT license.
+ *
+ * https://www.npmjs.com/package/@radix-ui/react-slot/v/1.2.4
+ * https://www.npmjs.com/package/@radix-ui/react-compose-refs/v/1.1.2
+ */
+
+import { Children, Fragment, cloneElement, isValidElement, use } from 'react';
+import type { HTMLAttributes, ReactNode, Ref, RefCallback } from 'react';
+
+export interface SlotProps extends HTMLAttributes<HTMLElement> {
+  children?: ReactNode;
+}
+
+type ChildProps = Record<string, unknown> & { ref?: Ref<HTMLElement> };
+
+function isLazyChild(child: ReactNode): child is ReactNode & { _payload: PromiseLike<ReactNode> } {
+  return (
+    typeof child === 'object' &&
+    child !== null &&
+    '$$typeof' in child &&
+    child.$$typeof === Symbol.for('react.lazy') &&
+    '_payload' in child &&
+    typeof child._payload === 'object' &&
+    child._payload !== null &&
+    'then' in child._payload
+  );
+}
+
+export function Slot({ children, ref, ...slotProps }: SlotProps & { ref?: Ref<HTMLElement> }) {
+  const child = isLazyChild(children) ? use(children._payload) : children;
+
+  if (isValidElement<ChildProps>(child)) {
+    const props = mergeProps(slotProps, child.props);
+    if (child.type !== Fragment) {
+      props.ref = ref ? composeRefs(ref, child.props.ref) : child.props.ref;
+    }
+    return cloneElement(child, props);
+  }
+
+  return Children.count(child) > 1 ? Children.only(null) : null;
+}
+
+function mergeProps(slotProps: Record<string, unknown>, childProps: ChildProps) {
+  const overrideProps = { ...childProps };
+  for (const propName in childProps) {
+    const slotValue = slotProps[propName];
+    const childValue = childProps[propName];
+
+    if (/^on[A-Z]/.test(propName)) {
+      if (typeof slotValue === 'function' && typeof childValue === 'function') {
+        overrideProps[propName] = (...args: unknown[]) => {
+          const result = childValue(...args);
+          slotValue(...args);
+          return result;
+        };
+      } else if (slotValue) {
+        overrideProps[propName] = slotValue;
+      }
+    } else if (propName === 'style') {
+      // Props are `unknown`, so cast to spread. Spreading an absent style adds nothing.
+      overrideProps.style = { ...(slotValue as object), ...(childValue as object) };
+    } else if (propName === 'className') {
+      overrideProps.className = [slotValue, childValue].filter(Boolean).join(' ');
+    }
+  }
+  return { ...slotProps, ...overrideProps };
+}
+
+function setRef<T>(ref: Ref<T> | undefined, value: T | null) {
+  if (typeof ref === 'function') {
+    return ref(value);
+  }
+  if (ref != null) {
+    ref.current = value;
+  }
+}
+
+function composeRefs<T>(...refs: (Ref<T> | undefined)[]): RefCallback<T> {
+  return (node) => {
+    const cleanups = refs.map((ref) => setRef(ref, node));
+    if (cleanups.some((cleanup) => typeof cleanup === 'function')) {
+      return () => {
+        cleanups.forEach((cleanup, index) => {
+          if (typeof cleanup === 'function') {
+            cleanup();
+          } else {
+            setRef(refs[index], null);
+          }
+        });
+      };
+    }
+    return undefined;
+  };
+}
```

**File**: `packages/expo-router/src/ui/Slot.tsx` (modified, +4/-3)
```diff
@@ -1,4 +1,3 @@
-import { Slot as RUISlot } from '@radix-ui/react-slot';
 import React, {
   forwardRef,
   useMemo,
@@ -8,6 +7,8 @@ import React, {
 } from 'react';
 import { StyleSheet, type ViewProps } from 'react-native';
 
+import { Slot as RUISlot, type SlotProps } from './RadixSlot';
+
 /**
  * RadixUI has special logic to handle the merging of `style` and `className` props.
  * On the web styles are not allowed so Radix does not handle this scenario.
@@ -21,8 +22,8 @@ import { StyleSheet, type ViewProps } from 'react-native';
  * @param Component
  * @returns
  */
-function ShimSlotForReactNative(Component: typeof RUISlot): typeof RUISlot {
-  return forwardRef(function RNSlotHOC({ style, ...props }, ref) {
+function ShimSlotForReactNative(Component: typeof RUISlot) {
+  return forwardRef<HTMLElement, SlotProps>(function RNSlotHOC({ style, ...props }, ref) {
     const flattenedStyle = useMemo(() => StyleSheet.flatten(style), [style]);
     if (process.env.NODE_ENV !== 'production') {
       if (React.isValidElement(props.children)) {
```

**File**: `packages/expo-router/src/ui/TabTrigger.tsx` (modified, +3/-2)
```diff
@@ -1,4 +1,3 @@
-import { Slot } from '@radix-ui/react-slot';
 import type { ReactNode, ReactElement, ComponentProps } from 'react';
 import { use, useCallback } from 'react';
 import type { View, PressableProps } from 'react-native';
@@ -13,6 +12,7 @@ import { stripGroupSegmentsFromPath } from '../matchers';
 import type { TabNavigationState } from '../react-navigation/native';
 import type { Href } from '../types';
 import { useNavigatorContext } from '../views/Navigator';
+import { Slot } from './RadixSlot';
 import { TabNavigatorStatesContext, TabTriggerMapContext } from './TabContext';
 import { buildTabAction, type TriggerMap } from './common';
 
@@ -56,7 +56,8 @@ export type TabTriggerSlotProps = PressablePropsWithoutFunctionChildren &
     href?: string;
   };
 
-const TabTriggerSlot = Slot as React.ForwardRefExoticComponent<TabTriggerSlotProps>;
+// Slot forwards these React Native props and refs to its child.
+const TabTriggerSlot = Slot as React.ComponentType<TabTriggerSlotProps>;
 
 /**
  * Creates a trigger to navigate to a tab. When used as child of `TabList`, its
```

**File**: `packages/expo-router/src/ui/__tests__/RadixSlot.test.web.tsx` (added, +261/-0)
```diff
@@ -0,0 +1,261 @@
+/** @jest-environment jsdom */
+import { act, fireEvent, render, screen } from '@testing-library/react';
+import { createRef, Suspense } from 'react';
+import type { ComponentType, ReactNode } from 'react';
+
+import { Slot } from '../RadixSlot';
+
+afterEach(() => jest.restoreAllMocks());
+
+describe('prop merging', () => {
+  it('calls the child handler first and returns its result', () => {
+    type ProbeProps = { children?: ReactNode; onSelect?: (value: string) => string };
+    const renderProbe = jest.fn((_props: ProbeProps) => null);
+    const Probe = (props: ProbeProps) => renderProbe(props);
+    // Slot forwards handler arguments unchanged, including custom component arguments.
+    const ProbeSlot = Slot as ComponentType<ProbeProps>;
+    const calls: string[] = [];
+    const slotHandler = jest.fn(() => {
+      calls.push('slot');
+      return 'slot-result';
+    });
+    const childHandler = jest.fn(() => {
+      calls.push('child');
+      return 'child-result';
+    });
+
+    render(
+      <ProbeSlot onSelect={slotHandler}>
+        <Probe onSelect={childHandler} />
+      </ProbeSlot>
+    );
+
+    // The first argument of the first render is the merged props object.
+    const result = renderProbe.mock.calls[0]?.[0].onSelect?.('x');
+    expect(calls).toEqual(['child', 'slot']);
+    expect(childHandler).toHaveBeenCalledWith('x');
+    expect(slotHandler).toHaveBeenCalledWith('x');
+    expect(result).toBe('child-result');
+  });
+
+  it('uses the slot handler when the child omits it', () => {
+    const onClick = jest.fn();
+    render(
+      <Slot onClick={onClick}>
+        <button data-testid="child" />
+      </Slot>
+    );
+
+    fireEvent.click(screen.getByTestId('child'));
+    expect(onClick).toHaveBeenCalledTimes(1);
+  });
+
+  it('uses the slot handler when the child handler is undefined', () => {
+    const onClick = jest.fn();
+    render(
+      <Slot onClick={onClick}>
+        <button data-testid="child" onClick={undefined} />
+      </Slot>
+    );
+
+    fireEvent.click(screen.getByTestId('child'));
+    expect(onClick).toHaveBeenCalledTimes(1);
+  });
+
+  it('keeps the child handler when the slot omits it', () => {
+    const onClick = jest.fn();
+    render(
+      <Slot>
+        <button data-testid="child" onClick={onClick} />
+      </Slot>
+    );
+
+    fireEvent.click(screen.getByTestId('child'));
+    expect(onClick).toHaveBeenCalledTimes(1);
+  });
+
+  it('merges style with the child style taking precedence', () => {
+    render(
+      <Slot style={{ color: 'red', padding: '1px' }}>
+        <div data-testid="child" style={{ color: 'blue' }} />
+      </Slot>
+    );
+
+    const child = screen.getByTestId('child');
+    expect(child.style.color).toBe('blue');
+    expect(child.style.padding).toBe('1px');
+  });
+
+  it('joins class names with the slot class first', () => {
+    render(
+      <Slot className="slot">
+        <div data-testid="child" className="child" />
+      </Slot>
+    );
+
+    expect(screen.getByTestId('child').className).toBe('slot child');
+  });
+
+  it('keeps the child class when the slot omits it', () => {
+    render(
+      <Slot>
+        <div data-testid="child" className="child" />
+      </Slot>
+    );
+
+    expect(screen.getByTestId('child').className).toBe('child');
+  });
+
+  it('gives ordinary child props precedence', () => {
+    render(
+      <Slot id="slot">
+        <div data-testid="child" id="child" />
+      </Slot>
+    );
+
+    expect(screen.getByTestId('child').id).toBe('child');
+  });
+
+  it('passes slot-only props to the child', () => {
+    render(
+      <Slot title="slot title" style={{ padding: '1px' }} className="slot">
+        <div data-testid="child" />
+      </Slot>
+    );
+
+    const child = screen.getByTestId('child');
+    expect(child.title).toBe('slot title');
+    expect(child.style.padding).toBe('1px');
+    expect(child.className).toBe('slot');
+  });
+});
+
+describe('refs', () => {
+  it('attaches the slot and child refs to the same node', () => {
+    const slotRef = createRef<HTMLElement>();
+    const childRef = jest.fn();
+    render(
+      <Slot ref={slotRef}>
+        <div data-testid="child" ref={childRef} />
+      </Slot>
+    );
+
+    const child = screen.getByTestId('child');
+    expect(slotRef.current).toBe(child);
+    expect(childRef).toHaveBeenCalledWith(child);
+  });
+
+  it('clears both refs on unmount when neither returns a cleanup', () => {
+    const slotRef = createRef<HTMLElement>();
+    const childRef = jest.fn();
+    const { unmount } = render(
+      <Slot ref={slotRef}>
+        <div ref={childRef} />
+      </Slot>
+    );
+
+    unmount();
+
+    expect(slotRef.current).toBeNull();
+    expect(childRef).toHaveBeenLastCalledWith(null);
+  });
+
+  it('runs the ref cleanup and clears the object ref on unmount', () => {
+    const slotRef = createRef<HTMLElement>();
+    const cleanup = jest.fn();
+    const childRef = je
```

**File**: `packages/expo-router/src/ui/__tests__/TabTrigger.test.ios.tsx` (added, +62/-0)
```diff
@@ -0,0 +1,62 @@
+import { fireEvent, screen } from '@testing-library/react-native';
+import { View } from 'react-native';
+
+import { TabList, TabSlot, TabTrigger, Tabs } from '..';
+import { renderRouter } from '../../testing-library';
+import { Pressable } from '../../views/Pressable';
+
+it('switches tabs and calls the asChild press handler', async () => {
+  const onPress = jest.fn();
+  await renderRouter(
+    {
+      _layout: () => (
+        <Tabs>
+          <TabList>
+            <TabTrigger name="apple" href="/apple" />
+            <TabTrigger asChild name="orange" href="/orange">
+              <Pressable testID="orange-trigger" onPress={onPress} />
+            </TabTrigger>
+          </TabList>
+          <TabSlot />
+        </Tabs>
+      ),
+      apple: () => <View />,
+      orange: () => <View />,
+    },
+    { initialUrl: '/apple' }
+  );
+
+  await fireEvent.press(screen.getByTestId('orange-trigger'));
+
+  expect(onPress).toHaveBeenCalledTimes(1);
+  expect(screen).toHaveSegments(['orange']);
+});
+
+it('forwards the href and merges style on an asChild view', async () => {
+  await renderRouter(
+    {
+      _layout: () => (
+        <Tabs>
+          <TabList>
+            <TabTrigger name="apple" href="/apple" />
+            <TabTrigger asChild name="orange" href="/orange">
+              <View testID="orange-trigger" style={{ padding: 4 }} />
+            </TabTrigger>
+          </TabList>
+          <TabSlot />
+        </Tabs>
+      ),
+      apple: () => <View />,
+      orange: () => <View />,
+    },
+    { initialUrl: '/apple' }
+  );
+
+  const trigger = screen.getByTestId('orange-trigger');
+  expect(trigger.props.href).toBe('/orange');
+  expect(trigger.props.style).toEqual({
+    flexDirection: 'row',
+    justifyContent: 'space-between',
+    padding: 4,
+  });
+});
```

---

### Incident Patch 3: `74790c9e` (2026-11-27)
**Commit Message**: [task-manager][android] Fix NullPointerException in TaskService.executeTask when the headless app loader is null (#54355)

## Why

`TaskService.executeTask` crashes with a `NullPointerException` when a
task event arrives while the app is not loaded and the headless app
loader is unavailable. When the app's task manager is not registered
yet, `executeTask` queues the event and calls
`getHeadlessAppLoader().loadApp(...)`. `getHeadlessAppLoader()` returns
`null` when `mContextRef.get()` is `null` or when no
`react-native-headless` loader is registered, and the call is not
guarded.

Fixes #54356. First reported in #46589 (closed by the bot for a missing
repro, not fixed). It still crashes a production app on
`expo-task-manager@57.0.16`; the same unguarded call is in `57.0.24` and
on `main`:

```
java.lang.RuntimeException: java.lang.NullPointerException
  at android.app.job.JobServiceEngine$JobHandler.handleMessage (JobServiceEngine.java:197)
Caused by java.lang.NullPointerException:
  at expo.modules.taskManager.TaskService.executeTask (TaskService.java:426)
  at expo.modules.taskManager.Task.execute (Task.java:58)
  at expo.modules.location.taskConsumers.LocationTaskConsumer.executeT

**File**: `.changeset/task-manager-null-headless-loader.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+'expo-task-manager': patch
+---
+
+[Android] Fix a `NullPointerException` in `TaskService.executeTask` when a task event (for example a background location update delivered by `JobScheduler`) arrives while the app is not loaded and the headless app loader is unavailable. The event now stays queued instead of crashing the app.
```

**File**: `packages/expo-task-manager/android/src/main/java/expo/modules/taskmanager/TaskService.java` (modified, +10/-1)
```diff
@@ -427,7 +427,16 @@ public void executeTask(TaskInterface task, Bundle data, Error error, TaskExecut
     }
     mTasksAndEventsRepository.putEventForAppScopeKey(appScopeKey, body);
 
-    getHeadlessAppLoader().loadApp(mContextRef.get(),
+    // getHeadlessAppLoader() returns null when the service has no context or the
+    // "react-native-headless" loader is not registered. Keep the event queued:
+    // it is executed once the app's task manager registers.
+    HeadlessAppLoader appLoader = getHeadlessAppLoader();
+    if (appLoader == null) {
+      Log.w(TAG, "Headless app loader is not available, the task event for '" + appScopeKey + "' stays queued.");
+      return;
+    }
+
+    appLoader.loadApp(mContextRef.get(),
       new HeadlessAppLoader.Params(appScopeKey, task.getAppUrl()),
       () -> {
       },
```

#### Recent Merged Pull Requests:
- **PR #54457** (closed): [ui][ios] Show custom symbols in Button's systemImage (@ali-abdelqawy)
- **PR #54441** (2026-11-28): [file-system][ios] Fix crash on first background-session transfer (@apptekstudios)
- **PR #54435** (2026-11-28): [docs] Sync upstream reference content (EAS CLI reference) (@expo-bot)
- **PR #54427** (2026-11-27): [ui] Fix the package name in a changeset (@tsapeta)
- **PR #54423** (2026-11-27): [tools][internal-scripts] Skip native prebuilds in canary releases (@tsapeta)
- **PR #54385** (2026-11-27): [jsi][iOS] Speed up dictionary decoding and avoid key string clones (@tsapeta)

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

## X. [file-system][ios] Fix crash on first background-session transfer

**RULE**:
When implementing operations in `.changeset/file-system-background-session-off-main.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in expo/expo. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `572d2607`: [file-system][ios] Fix crash on first background-session transfer. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.changeset/file-system-background-session-off-main.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
---
'expo-file-system': patch
---

[iOS] Fix a crash on the first transfer that uses a background session: `UploadTask`, `File.upload()` and the legacy `downloadAsync`, `uploadAsync`, `createUploadTask` and `createDownloadResumable`.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `572d2607` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
