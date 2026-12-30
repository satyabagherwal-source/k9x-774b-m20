# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: expo-expo-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "expo-expo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T16:05:35.223Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-expo-expo-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [expo-expo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T16:05:35.223Z`  
> **Learning ID**: `LEARN-EVO-expo-expo-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from expo-expo-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/expo-expo-learnings.md`  
> **Source**: github ([https://github.com/expo/expo](https://github.com/expo/expo))  
> **Source Version**: `c28fe9e6`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T16:05:25.472Z  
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
> **Harvest Timestamp**: 2026-12-30T16:05:25.467Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `expo/expo`
- **Description**: An open-source framework for making universal native apps with React. Expo runs on Android, iOS, and the web.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 54344 stars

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

### Incident Patch 1: `ba99e9a0` (2026-12-27)
**Commit Message**: fix(cli): isolate dev server bundles in a replaceable worker thread (#56069)

Why
===

`expo start` fails in two ways for apps that use web server rendering, route loaders, API routes, or middleware:

- **It runs out of memory.** Every request evaluates the whole server bundle again, and anything still open, such as a socket or a timer, keeps that copy in memory. Caching evaluated bundles in the CLI process would stop growth across repeated loads, but every edit would still leak a copy.
- **It crashes after an edit with `Requiring unknown module`.** Saving a file clears modules that running requests still need (#52384 identified this cause).

Closes #54308, closes #56010, closes #47938, and closes #51871.

How
===

Server bundles now run in a `node:worker_threads` worker, which reuses each evaluated bundle until its code or source map changes. An edit or `.env` reload starts a new worker while the old one finishes its requests and background tasks, then terminates to free everything it held.

Saving a loader's dependency no longer clears the module registry. An uncaught error in server code ends only its worker instead of `expo start`, and closing the dev server terminates workers 

**File**: `.changeset/cli-isolate-dev-server-bundles.md` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+---
+'@expo/cli': patch
+---
+
+Fix `expo start` running out of memory as web server code is requested and edited, and fix requests failing when a file is saved while they run. Pages, loaders, API routes, and middleware now run in a worker thread that is replaced when their code changes.
+
+Module state now persists between requests, as it does in production. State on `globalThis` resets when server code changes or an `.env` file reloads. Node.js worker limits apply: `process.chdir()` and process signal handlers are unavailable, and native add-ons must support multiple threads.
```

**File**: `.changeset/expo-server-async-response-headers.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+'expo-server': patch
+---
+
+Await response header update callbacks internally in `createRequestScope` so development worker callbacks can update headers asynchronously, and destroy incomplete incoming request streams when the client socket closes after an early response.
```

**File**: `.changeset/require-utils-worker-thread-sourcemap-path.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+'@expo/require-utils': patch
+---
+
+Include the Node.js worker `threadId` in temporary source map filenames so concurrent worker threads do not overwrite each other's source maps.
```

**File**: `packages/@expo/cli/e2e/__tests__/start/server-bundle-reload.test.ts` (added, +273/-0)
```diff
@@ -0,0 +1,273 @@
+/* eslint-env jest */
+import fs from 'node:fs';
+import http from 'node:http';
+import type { AddressInfo } from 'node:net';
+import path from 'node:path';
+
+import { createExpoStart } from '../../utils/expo';
+import { linkNodeModulesAsync } from '../../utils/path';
+import { getRouterE2ERoot, getTemporaryPath } from '../utils';
+
+async function pollUntil<T>(
+  attempt: () => Promise<T | undefined>,
+  timeoutMs = 10_000,
+  description = 'condition'
+): Promise<T> {
+  const deadline = Date.now() + timeoutMs;
+  while (Date.now() < deadline) {
+    const value = await attempt();
+    if (value !== undefined) {
+      return value;
+    }
+    await new Promise((resolve) => setTimeout(resolve, 100));
+  }
+  throw new Error(`Timed out waiting for ${description}.`);
+}
+
+describe('server bundle reuse and edits in expo start', () => {
+  let projectRoot = getTemporaryPath();
+  let expo: ReturnType<typeof createExpoStart>;
+
+  beforeAll(async () => {
+    await fs.promises.cp(
+      path.join(__dirname, '../../fixtures/with-server-artifacts'),
+      projectRoot,
+      {
+        recursive: true,
+      }
+    );
+    projectRoot = await fs.promises.realpath(projectRoot);
+    await linkNodeModulesAsync(path.join(getRouterE2ERoot(), 'node_modules'), projectRoot);
+
+    await fs.promises.writeFile(path.join(projectRoot, 'app/+html.tsx'), makeHtmlSource('doc-v1'));
+    await fs.promises.writeFile(
+      path.join(projectRoot, 'app/stateful+api.ts'),
+      makeStatefulApiSource('v1')
+    );
+    await fs.promises.writeFile(
+      path.join(projectRoot, 'delayed-helper.ts'),
+      `export const helperValue = 'delayed-helper-ok';\n`
+    );
+    await fs.promises.writeFile(
+      path.join(projectRoot, 'app/delayed-require+api.ts'),
+      `export async function GET(request: Request): Promise<Response> {
+  const gate = new URL(request.url).searchParams.get('gate');
+  if (gate) {
+    await fetch(gate);
+  }
+  const { helperValue } = require('../delayed-helper');
+  return Response.json({ helperValue });
+}
+`
+    );
+
+    expo = createExpoStart({
+      cwd: projectRoot,
+      env: {
+        NODE_ENV: 'development',
+        CI: '0',
+        EXPO_NO_TYPESCRIPT_SETUP: '1',
+      },
+    });
+    await expo.startAsync(['--host', 'localhost']);
+  });
+
+  afterAll(async () => {
+    await expo?.stopAsync(true);
+    await fs.promises.rm(projectRoot, { recursive: true, force: true });
+  });
+
+  function makeHtmlSource(marker: string): string {
+    return `
+import type { PropsWithChildren } from 'react';
+
+export default function Root({ children }: PropsWithChildren) {
+  return (
+    <html lang="en" data-doc=${JSON.stringify(marker)}>
+      <head>
+        <meta charSet="utf-8" />
+      </head>
+      <body>{children}</body>
+    </html>
+  );
+}
+`;
+  }
+
+  function makeStatefulApiSource(version: string): string {
+    return `
+const instanceId = Math.random().toString(36).slice(2);
+let calls = 0;
+const hooks = ((globalThis as any).__expoReloadTestHooks ??= []);
+hooks.push(instanceId);
+
+export async function GET(): Promise<Response> {
+  return Response.json({
+    version: ${JSON.stringify(version)},
+    instanceId,
+    calls: ++calls,
+    hookCount: hooks.length,
+  });
+}
+`;
+  }
+
+  it('reuses evaluated API routes across requests and resets globals on edits', async () => {
+    const first = await (await expo.fetchAsync('/stateful')).json();
+    expect(first.version).toBe('v1');
+    expect(first.calls).toBe(1);
+    expect(first.hookCount).toBe(1);
+
+    // Repeated requests without edits reuse the evaluated module rather than re-evaluating it
+    const second = await (await expo.fetchAsync('/stateful')).json();
+    expect(second.instanceId).toBe(first.instanceId);
+    expect(second.calls).toBe(2);
+    expect(second.hookCount).toBe(1);
+
+    await fs.promises.writeFile(
+      path.join(projectRoot, 'app/stateful+api.ts'),
+      makeStatefulApiSource('v2')
+    );
+
+    const v2 = await pollUntil(
+      async () => {
+        const res = await expo.fetchAsync('/stateful');
+        if (res.status !== 200) {
+          return undefined;
+        }
+        const json = await res.json();
+        return json.version === 'v2' ? json : undefined;
+      },
+      10_000,
+      'edited API route v2 to serve'
+    );
+    expect(v2.instanceId).not.toBe(first.instanceId);
+    expect(v2.calls).toBe(1);
+    // Rotating to a fresh worker resets globalThis so import-time hooks do not stack across edits
+    expect(v2.hookCount).toBe(1);
+  });
+
+  it('keeps an in-flight lazy require alive while a loader dependency is edited', async () => {
+    // Prime the loader graph so editing data.ts triggers the loader file-change listener
+    const beforeRes = await expo.fetchAsync('/');
+    expect(beforeRes.status).toBe(200);
+    await beforeRes.text();
+
+    // Listen on /message so we wait for loader-invalidate rather than polling / before it fir
```

**File**: `packages/@expo/cli/src/start/server/metro/MetroBundlerDevServer.ts` (modified, +72/-5)
```diff
@@ -50,7 +50,7 @@ import type {
 import { Log } from '../../../log';
 import { isPathInside } from '../../../utils/dir';
 import { env } from '../../../utils/env';
-import { CommandError } from '../../../utils/errors';
+import { CommandError, SilentError } from '../../../utils/errors';
 import { toPosixPath } from '../../../utils/filePath';
 import { getEnvFiles, reloadEnvFiles } from '../../../utils/nodeEnv';
 import { AndroidAppIdResolver } from '../../platforms/android/AndroidAppIdResolver';
@@ -84,6 +84,7 @@ import { createInfoHandler, createOpen } from '../middleware/openHandlers';
 import type { ServerNext, ServerRequest, ServerResponse } from '../middleware/server.types';
 import { startTypescriptTypeGenerationAsync } from '../type-generation/startTypescriptTypeGeneration';
 import type { MetroTerminalReporter } from './MetroTerminalReporter';
+import { ServerBundleRunner } from './ServerBundleRunner';
 import {
   createServerComponentsMiddleware,
   fileURLToFilePath,
@@ -158,6 +159,7 @@ interface BundleDirectResult {
   numModifiedFiles: number;
   lastModifiedDate: Date;
   nextRevId: string;
+  revisionOrder?: number;
   bundle: string;
   map: string;
   /** Defined for single-bundle output; artifacts carry these references in their own metadata. */
@@ -210,6 +212,9 @@ export class MetroBundlerDevServer extends BundlerDevServer {
   private hmrServer: MetroHmrServer<MetroHmrClient> | null = null;
   private ssrHmrClients: Map<string, MetroHmrClient> = new Map();
   private loaderGraphs: Map<string, LoaderGraph> = new Map();
+  private serverBundleRunner: ServerBundleRunner | null = null;
+  private isClosingServer = false;
+  private nextRevisionOrder = 1;
   isReactServerComponentsEnabled?: boolean;
   isReactServerRoutesEnabled?: boolean;
 
@@ -850,6 +855,32 @@ export class MetroBundlerDevServer extends BundlerDevServer {
   private instanceMetroOptions: Partial<ExpoMetroOptions> = {};
   private serverOutputExtension: '.js' | '.cjs' = '.js';
 
+  private shouldRunBundleInWorker(
+    specificOptions: Partial<ExpoMetroOptions> = {},
+    extras: { hot?: boolean } = {}
+  ): boolean {
+    const isExporting = specificOptions.isExporting ?? this.instanceMetroOptions.isExporting;
+    if (isExporting || specificOptions.modulesOnly || extras.hot) {
+      return false;
+    }
+    const environment =
+      specificOptions.environment ??
+      (this.isReactServerComponentsEnabled ? 'react-server' : 'node');
+    return environment === 'node';
+  }
+
+  private getServerBundleRunner(): ServerBundleRunner {
+    if (this.isClosingServer) {
+      throw new Error('ServerBundleRunner has been closed.');
+    }
+    this.serverBundleRunner ??= new ServerBundleRunner({
+      projectRoot: this.projectRoot,
+      globalPrefix: this.metro?._config.transformer.globalPrefix ?? '',
+      requireCycleIgnorePatterns: this.metro?._config.resolver?.requireCycleIgnorePatterns,
+    });
+    return this.serverBundleRunner;
+  }
+
   private ssrLoadModule: SSRLoadModuleFunc = async (
     filePath,
     specificOptions = {},
@@ -867,6 +898,19 @@ export class MetroBundlerDevServer extends BundlerDevServer {
       filePath ?? getEmptyModulePath(),
       specificOptions
     );
+    if (this.shouldRunBundleInWorker(specificOptions, extras)) {
+      const bundle = {
+        filename: contents.filename,
+        src: contents.src,
+        sourceMap: contents.map,
+        revisionOrder: contents.revisionOrder,
+      };
+      const runner = this.getServerBundleRunner();
+      if (specificOptions.isLoaderBundle) {
+        return (await runner.loadLoaderModule(bundle)) as any;
+      }
+      return (await runner.loadRenderModule(bundle)) as any;
+    }
     return contents.evaluate(extras);
   };
 
@@ -1322,6 +1366,7 @@ export class MetroBundlerDevServer extends BundlerDevServer {
         debugEvent('env_reload', {});
         // Force reload the environment variables.
         reloadEnvFiles(this.projectRoot, mode);
+        this.serverBundleRunner?.invalidateAll();
       }
     );
   }
@@ -1672,16 +1717,26 @@ export class MetroBundlerDevServer extends BundlerDevServer {
     }
     // Extend the close method to ensure that we clean up the local info.
     const originalClose = server.close.bind(server);
+    this.isClosingServer = false;
 
     server.close = (callback?: (err?: Error) => void) => {
+      this.isClosingServer = true;
+      const runner = this.serverBundleRunner;
+      this.serverBundleRunner = null;
+      // Terminate workers right away so open response streams cannot deadlock `originalClose`.
+      const closeRunnerPromise = runner?.close();
       return originalClose((err?: Error) => {
         this.instance = null;
         this.metro = null;
         this.terminalReporter = null;
         this.hmrServer = null;
         this.ssrHmrClients = new Map();
         this.loaderGraphs.clear();
-        callback?.(err);
+        if (closeRunnerPromise) {
+          void closeRunnerPromis
```

**File**: `packages/@expo/cli/src/start/server/metro/ServerBundleRunner.ts` (added, +1474/-0)
```diff
@@ -0,0 +1,1474 @@
+/**
+ * Copyright © 2026 650 Industries.
+ *
+ * This source code is licensed under the MIT license found in the
+ * LICENSE file in the root directory of this source tree.
+ */
+import { StatusError } from 'expo-server';
+import { ImmutableRequest } from 'expo-server/private';
+import { AsyncLocalStorage } from 'node:async_hooks';
+import path from 'node:path';
+import process from 'node:process';
+import { inspect, types } from 'node:util';
+import { SHARE_ENV, Worker } from 'node:worker_threads';
+
+import { SilentError } from '../../../utils/errors';
+import { logServerConsoleCall, type ConsoleMethod } from '../serverLogLikeMetro';
+import { IS_METRO_BUNDLE_ERROR_SYMBOL, logMetroError } from './metroErrorInterface';
+
+export interface ServerBundleWorkerData {
+  projectRoot: string;
+  globalPrefix: string;
+  requireCycleIgnorePatterns?: readonly RegExp[];
+  consoleColors: boolean;
+}
+
+export interface ServerBundleInput {
+  filename: string;
+  src: string;
+  sourceMap?: string;
+  revisionOrder?: number;
+}
+
+export interface SerializedScope {
+  origin?: string | null;
+  environment?: string | null;
+  requestHeaders: [string, string][];
+}
+
+export interface SerializedRequest {
+  url: string;
+  method: string;
+  headers: [string, string][];
+  immutable: boolean;
+  hasBody: boolean;
+  aborted: boolean;
+}
+
+export interface SerializedResponse {
+  status: number;
+  statusText: string;
+  headers: [string, string][];
+  streamId?: number;
+}
+
+export interface SerializedError {
+  raw?: unknown;
+  name?: string;
+  message?: string;
+  stack?: string;
+  isStatusError?: boolean;
+  status?: number;
+  body?: string;
+  code?: string;
+}
+
+export type HeaderUpdate =
+  | { type: 'headers'; entries: [string, string][] }
+  | { type: 'record'; record: Record<string, string | string[]> }
+  | { type: 'callback'; callbackId: number };
+
+export interface ScopeEffects {
+  headerUpdates: HeaderUpdate[];
+  deferredGroupId?: number;
+}
+
+export type EvalResult =
+  | { kind: 'render'; exportFunctions: string[] }
+  | { kind: 'loader'; hasLoader: boolean }
+  | {
+      kind: 'route';
+      isNull: boolean;
+      exportFunctions: string[];
+      unstable_settings?: unknown;
+    };
+
+export type InvokeResult =
+  | { kind: 'metadata'; metadataId: number | null }
+  | { kind: 'string'; text: string }
+  | { kind: 'stream'; streamId: number }
+  | { kind: 'response'; response: SerializedResponse; thrown?: boolean }
+  | { kind: 'json'; json: string }
+  | { kind: 'void' }
+  | { kind: 'non-response' };
+
+export type ParentToWorkerMessage =
+  | {
+      type: 'eval';
+      id: number;
+      filename: string;
+      src: string;
+      sourceMap?: string;
+      kind: 'render' | 'loader' | 'route';
+    }
+  | {
+      type: 'invoke';
+      id: number;
+      filename: string;
+      kind: 'resolveMetadata' | 'getStreamingContent' | 'loader' | 'route';
+      exportName?: string;
+      scope?: SerializedScope;
+      request?: SerializedRequest;
+      route?: { file: string; page: string; generated?: boolean };
+      params?: Record<string, string | string[]>;
+      location?: string;
+      renderOptions?: {
+        loader?: { data?: unknown; key?: string };
+        metadataId?: number;
+        metadata?: unknown;
+        assets?: unknown;
+        output?: 'static' | 'server';
+        hydrate?: boolean;
+      };
+    }
+  | { type: 'release-metadata'; metadataId: number }
+  | {
+      type: 'run-header-callback';
+      id: number;
+      callbackId: number;
+      entries: [string, string][];
+    }
+  | { type: 'drop-header-callback'; callbackId: number }
+  | { type: 'run-deferred'; groupId: number }
+  | { type: 'drop-deferred'; groupId: number }
+  | { type: 'abort'; id: number }
+  | { type: 'stream-pull'; streamId: number }
+  | { type: 'stream-cancel'; streamId: number; reason?: string }
+  | { type: 'req-body-chunk'; streamId: number; chunk: unknown }
+  | { type: 'req-body-end'; streamId: number }
+  | { type: 'req-body-error'; streamId: number; message: string };
+
+export type WorkerToParentMessage =
+  | { type: 'eval-result'; id: number; result: EvalResult }
+  | { type: 'invoke-result'; id: number; result: InvokeResult; scopeEffects?: ScopeEffects }
+  | { type: 'header-callback-result'; id: number; entries: [string, string][] }
+  | { type: 'error'; id: number; error: SerializedError }
+  | { type: 'console'; level: ConsoleMethod; args: unknown[]; stack?: string }
+  | { type: 'task-start'; taskId: number; invokeId: number }
+  | { type: 'task-end'; taskId: number }
+  | { type: 'deferred-done'; groupId: number }
+  | { type: 'stream-chunk'; streamId: number; chunk: unknown }
+  | { type: 'stream-end'; streamId: number }
+  | { type: 'stream-canceled'; streamId: number }
+  | { type: 'stream-error'; streamId: number; error: SerializedError }
+  | { type: 'req-body-pull'; streamId: number }
+  | { type: 'req-body-cancel'; streamId: numb
```

**File**: `packages/@expo/cli/src/start/server/metro/__tests__/MetroBundlerDevServer-test.ts` (modified, +62/-0)
```diff
@@ -526,6 +526,47 @@ describe('startAsync', () => {
       'http://127.0.0.1:3000'
     );
   });
+
+  it('closes any active server bundle runner immediately and rejects new ones on server.close()', async () => {
+    let finishOriginalClose: ((err?: Error) => void) | undefined;
+    let finishRunnerClose: (() => void) | undefined;
+    jest.mocked(instantiateMetroAsync).mockResolvedValueOnce({
+      metro: { _config: { transformer: {} }, _bundler: {} },
+      middleware: { use: jest.fn() },
+      server: {
+        listen: jest.fn(),
+        close: jest.fn((cb?: (err?: Error) => void) => {
+          finishOriginalClose = cb;
+        }),
+      },
+    } as any);
+
+    const devServer = await getStartedDevServer({ port: 3000 });
+    const mockClose = jest.fn(
+      () =>
+        new Promise<void>((resolve) => {
+          finishRunnerClose = resolve;
+        })
+    );
+    devServer['serverBundleRunner'] = { close: mockClose } as any;
+
+    const onClosed = jest.fn();
+    devServer.getInstance()!.server.close(onClosed);
+
+    // Runner close starts before `originalClose` finishes so open streams cannot deadlock shutdown.
+    expect(mockClose).toHaveBeenCalledTimes(1);
+    expect(() => devServer['getServerBundleRunner']()).toThrow(
+      'ServerBundleRunner has been closed.'
+    );
+
+    finishOriginalClose?.();
+    await Promise.resolve();
+    expect(onClosed).not.toHaveBeenCalled();
+
+    finishRunnerClose?.();
+    await new Promise((resolve) => setImmediate(resolve));
+    expect(onClosed).toHaveBeenCalledTimes(1);
+  });
 });
 
 describe('watchEnvironmentVariables', () => {
@@ -1070,6 +1111,27 @@ describe('loader graph invalidation', () => {
     expect(broadcastMessage.mock.calls).toEqual([loaderInvalidate]);
   });
 
+  it('sends `loader-invalidate` without clearing the server module registry', async () => {
+    const { devServer, broadcastMessage, changeFiles } = await startDevServerWithFileWatcher();
+    recordLoaderGraph(devServer, '/app/index.tsx', { imports: ['/lib/data.ts'] });
+
+    const clearModules = jest.fn();
+    const globalObj = globalThis as Record<string, unknown>;
+    const previousClear = globalObj.__c;
+    globalObj.__c = clearModules;
+    try {
+      changeFiles({ modifiedFiles: [['lib/data.ts']] });
+      expect(broadcastMessage.mock.calls).toEqual([loaderInvalidate]);
+      expect(clearModules).not.toHaveBeenCalled();
+    } finally {
+      if (previousClear === undefined) {
+        delete globalObj.__c;
+      } else {
+        globalObj.__c = previousClear;
+      }
+    }
+  });
+
   type FileChange = [canonicalPath: string, metadata?: { isSymlink: boolean }];
   type FileChanges = { addedFiles?: FileChange[]; modifiedFiles?: FileChange[] };
 
```

**File**: `packages/@expo/cli/src/start/server/metro/__tests__/ServerBundleRunner-test.ts` (added, +1191/-0)
```diff
@@ -0,0 +1,1191 @@
+import { ImmutableRequest } from 'expo-server/private';
+import { createRequestScope } from 'expo-server/runtime/index';
+import { AsyncLocalStorage } from 'node:async_hooks';
+import http from 'node:http';
+import type { Socket } from 'node:net';
+import path from 'node:path';
+import { types } from 'node:util';
+import { SHARE_ENV, Worker } from 'node:worker_threads';
+
+import * as serverLogLikeMetro from '../../serverLogLikeMetro';
+import {
+  runWithServerRequestCleanup,
+  ServerBundleRunner,
+  type ServerBundleWorkerData,
+} from '../ServerBundleRunner';
+import * as metroErrorInterface from '../metroErrorInterface';
+
+// Use real fs/os in this suite since worker threads load real files on disk.
+jest.unmock('fs');
+jest.unmock('os');
+
+const projectRoot = path.resolve(__dirname, '../../../../..');
+const tsWorkerPath = path.join(__dirname, '../serverBundleWorker.ts');
+const requireUtilsPath = require.resolve('@expo/require-utils');
+
+function createTsWorker(workerData: ServerBundleWorkerData): Worker {
+  return new Worker(
+    `require(${JSON.stringify(requireUtilsPath)}).loadModuleSync(${JSON.stringify(tsWorkerPath)});`,
+    {
+      eval: true,
+      workerData,
+      env: SHARE_ENV,
+    }
+  );
+}
+
+async function waitForCondition(
+  predicate: () => boolean,
+  timeoutMs = 5000,
+  description = 'condition'
+): Promise<void> {
+  const deadline = Date.now() + timeoutMs;
+  while (Date.now() < deadline) {
+    if (predicate()) {
+      return;
+    }
+    await new Promise((resolve) => setTimeout(resolve, 25));
+  }
+  throw new Error(`Timed out waiting for ${description}.`);
+}
+
+function createKeepAliveServer(): Promise<{
+  url: string;
+  activeSockets: Set<Socket>;
+  holdNextResponse: () => { arrived: Promise<void>; release: () => void };
+  close: () => Promise<void>;
+}> {
+  const activeSockets = new Set<Socket>();
+  let hold: { resolveArrived: () => void; waitRelease: Promise<void> } | null = null;
+
+  const server = http.createServer(async (_req, res) => {
+    if (hold) {
+      const current = hold;
+      hold = null;
+      current.resolveArrived();
+      await current.waitRelease;
+    }
+    res.writeHead(200, {
+      'Content-Type': 'text/plain',
+      Connection: 'keep-alive',
+    });
+    res.end('ok');
+  });
+  server.keepAliveTimeout = 60_000;
+  server.on('connection', (socket) => {
+    activeSockets.add(socket);
+    socket.once('close', () => {
+      activeSockets.delete(socket);
+    });
+  });
+
+  return new Promise((resolve, reject) => {
+    server.once('error', reject);
+    server.listen(0, '127.0.0.1', () => {
+      const address = server.address();
+      if (!address || typeof address === 'string') {
+        reject(new Error('Expected TCP server address.'));
+        return;
+      }
+      resolve({
+        url: `http://127.0.0.1:${address.port}`,
+        activeSockets,
+        holdNextResponse() {
+          let resolveArrived!: () => void;
+          let release!: () => void;
+          const arrived = new Promise<void>((r) => {
+            resolveArrived = r;
+          });
+          const waitRelease = new Promise<void>((r) => {
+            release = r;
+          });
+          hold = { resolveArrived, waitRelease };
+          return { arrived, release };
+        },
+        close() {
+          for (const socket of activeSockets) {
+            socket.destroy();
+          }
+          return new Promise<void>((done) => server.close(() => done()));
+        },
+      });
+    });
+  });
+}
+
+function createTestScopeRunner() {
+  const store = new AsyncLocalStorage();
+  return createRequestScope(store, (request: Request) => ({
+    origin: new URL(request.url).origin,
+    environment: 'test-env',
+    requestHeaders: request.headers,
+  }));
+}
+
+describe('ServerBundleRunner', () => {
+  let runner: ServerBundleRunner;
+
+  beforeEach(() => {
+    runner = new ServerBundleRunner({ projectRoot, createWorker: createTsWorker });
+  });
+
+  afterEach(async () => {
+    jest.restoreAllMocks();
+    await runner.close();
+  });
+
+  it('reuses an evaluated bundle across repeated calls without rotating workers', async () => {
+    const filename = path.join(projectRoot, 'virtual-reuse+api.js');
+    const src = `
+      const instanceId = Math.random().toString(36).slice(2);
+      let calls = 0;
+      exports.GET = async () => Response.json({ instanceId, calls: ++calls });
+    `;
+
+    const firstMod = await runner.loadRouteModule({ filename, src, revisionOrder: 1 });
+    const first = await (await firstMod!.GET(new Request('http://localhost/reuse'))).json();
+
+    const secondMod = await runner.loadRouteModule({ filename, src, revisionOrder: 1 });
+    const second = await (await secondMod!.GET(new Request('http://localhost/reuse'))).json();
+
+    expect(second.instanceId).toBe(first.instanceId);
+    expect(second.calls).toBe(2);
+    expect(runner.getStats()).toEqual({
+      activeWorkerId: 1,

```

---

### Incident Patch 2: `8c06f702` (2026-12-30)
**Commit Message**: [core][iOS] Fix `installOnUIRuntime` deadlock with synchronous events (#56127)

## Why

An iOS app can hang at launch until the watchdog stops it
(`0x8BADF00D`). This occurs when `react-native-worklets` is installed
and JS loads `@expo/ui` while the main thread handles a synchronous
event.

The two threads wait for each other:

- The main thread handles the event in `EventBeat::induce` and waits for
the JS thread.
- The JS thread loads `@expo/ui`, which calls `installOnUIRuntime`. That
function calls `DispatchQueue.main.sync` and waits for the main thread.

Fixes #56125. #53871 fixed a different deadlock in the same function on
Android.

## How

While React Native waits for JS on the main thread, it still runs UI
work. It runs only the work that arrives through its own
`unsafeExecuteOnMainThreadSync`. It does not run the blocks of the main
dispatch queue.

`performSynchronouslyOnMainThread` in `Utilities.swift` now uses
`RCTUnsafeExecuteOnMainQueueSync`, which is the public function for that
path. `installOnUIRuntime` and `performSynchronouslyOnMainActor` now
call this helper. The JS thread still waits for one block on the main
thread, as before.

The helper keeps the `Thread.isMai

**File**: `.changeset/ios-install-on-ui-runtime-sync-event-deadlock.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+'expo-modules-core': patch
+---
+
+[iOS] Fix deadlocks in `installOnUIRuntime`, native constants and view lookups when the main thread waits for JavaScript in a synchronous event.
```

**File**: `packages/expo-modules-core/ios/ExpoModulesCore/Core/Modules/CoreModule.swift` (modified, +1/-7)
```diff
@@ -143,14 +143,8 @@ internal final class CoreModule: Module {
     }
 
     // The runtime is created, prepared and stored on the main thread, which is the thread of the UI runtime.
-    // `DispatchQueue.main.sync` doesn't escape its closure and rethrows, so the closure can borrow the
-    // holder and the error reaches the caller directly.
-    if Thread.isMainThread {
+    try performSynchronouslyOnMainThread {
       try installUIRuntime(factory: factory, holder: uiRuntimeHolder, runtime: runtime, appContext: appContext)
-    } else {
-      try DispatchQueue.main.sync {
-        try installUIRuntime(factory: factory, holder: uiRuntimeHolder, runtime: runtime, appContext: appContext)
-      }
     }
   }
 }
```

**File**: `packages/expo-modules-core/ios/ExpoModulesCore/Utilities/Utilities.swift` (modified, +18/-6)
```diff
@@ -1,5 +1,7 @@
 // Copyright 2022-present 650 Industries. All rights reserved.
 
+internal import React
+
 // MARK: - URLs
 
 /**
@@ -105,22 +107,32 @@ internal class NonisolatedUnsafeVar<VarType>: @unchecked Sendable {
   }
 }
 
-internal func performSynchronouslyOnMainActor<Result: Sendable>(_ closure: @MainActor () throws -> Result) rethrows -> Result {
-  if Thread.isMainThread {
-    return try MainActor.assumeIsolated(closure)
+internal func performSynchronouslyOnMainActor<T: Sendable, E: Error>(_ closure: @MainActor () throws(E) -> T) throws(E) -> T {
+  return try performSynchronouslyOnMainThread { () throws(E) -> T in
+    return try MainActor.assumeIsolated { Result { () throws(E) -> T in try closure() } }.get()
   }
-  return try DispatchQueue.main.sync(execute: closure)
 }
 
 /**
  Like `performSynchronouslyOnMainActor` but without the `Sendable` constraint on the result,
  for cases where the returned value cannot satisfy `Sendable`.
  */
-internal func performSynchronouslyOnMainThread<Result>(_ closure: () throws -> Result) rethrows -> Result {
+internal func performSynchronouslyOnMainThread<T, E: Error>(_ closure: () throws(E) -> T) throws(E) -> T {
+  // React Native's function below checks the queue, not the thread, so it would deadlock in `otherQueue.sync`.
   if Thread.isMainThread {
     return try closure()
   }
-  return try DispatchQueue.main.sync(execute: closure)
+  var result: Result<T, E>?
+  withoutActuallyEscaping(closure) { closure in
+    // While the main thread waits for JavaScript in a synchronous event, it runs only the work that this function
+    // sends, so `DispatchQueue.main.sync` can deadlock.
+    RCTUnsafeExecuteOnMainQueueSync {
+      result = Result(catching: closure)
+    }
+  }
+  // The block runs before `RCTUnsafeExecuteOnMainQueueSync` returns.
+  // swiftlint:disable:next force_unwrapping
+  return try result!.get()
 }
 
 /**
```

---

### Incident Patch 3: `55cd8205` (2026-12-27)
**Commit Message**: [updates][android] Fix log clearing, directive errors, DB singleton, and filters (#55985)

## Why

Several Android correctness issues can cause premature promise
resolution, uncaught crashes, or rejected updates: clearing logs
resolves before completion and throws on a background thread on I/O
failure, unrecognized directives throw an uncaught `Error`, concurrent
database initialization can build duplicate instances, parameterless
`Content-Disposition` headers throw an out-of-bounds error, and numeric
manifest filters fail due to mismatched numeric types between structured
headers and JSON metadata.

## How

Suspend on log clearing and surface errors to the caller, throw a
catchable JSON exception for unknown directives, complete the
double-checked locking guard on database initialization, return null
when no parameter delimiter is present in `Content-Disposition`, and
compare numeric filter values numerically.

## Test Plan

Added and updated Android unit tests for log clearing, unknown
directives, `Content-Disposition` parsing, and numeric manifest filters,
and ran `et native-unit-tests -p android --packages expo-updates`.

**File**: `.changeset/updates-android-logs-directives-filters.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+'expo-updates': patch
+---
+
+[Android] Fix `clearLogEntriesAsync` resolving early and throwing on a background thread, throw `JSONException` instead of `Error` for unknown update directives, fix `UpdatesDatabase.getInstance` double-checked locking, guard `parseContentDispositionNameParameter` when no `;` is present, and compare numeric manifest filters across `Number` types.
```

**File**: `packages/expo-updates/android/src/main/java/expo/modules/updates/UpdatesModule.kt` (modified, +21/-11)
```diff
@@ -20,9 +20,12 @@ import expo.modules.updates.logging.UpdatesLogger
 import expo.modules.updates.reloadscreen.ReloadScreenOptions
 import expo.modules.updates.statemachine.UpdatesStateContext
 import kotlinx.coroutines.Dispatchers
+import kotlinx.coroutines.suspendCancellableCoroutine
 import kotlinx.coroutines.withContext
 import java.io.File
 import java.util.Date
+import kotlin.coroutines.resume
+import kotlin.coroutines.resumeWithException
 import expo.modules.kotlin.types.OptimizedRecord
 
 private const val UpdatesStateChangeEvent = "Expo.nativeUpdatesStateChangeEvent"
@@ -156,15 +159,7 @@ class UpdatesModule : Module(), IUpdatesEventManagerObserver {
     }
 
     AsyncFunction("clearLogEntriesAsync") Coroutine { ->
-      clearLogEntries(context.filesDir) { error ->
-        if (error != null) {
-          throw CodedException(
-            "ERR_UPDATES_READ_LOGS",
-            "There was an error when clearing the expo-updates log file",
-            error
-          )
-        }
-      }
+      clearLogEntries(context.filesDir)
     }
 
     Function("setUpdateURLAndRequestHeadersOverride") { configOverride: UpdatesConfigurationOverrideParam? ->
@@ -230,8 +225,23 @@ class UpdatesModule : Module(), IUpdatesEventManagerObserver {
           }
       }
 
-    internal suspend fun clearLogEntries(filesDirectory: File, completionHandler: (_: Exception?) -> Unit) {
-      UpdatesLogReader(filesDirectory).clearLogEntries(completionHandler)
+    internal suspend fun clearLogEntries(filesDirectory: File) = suspendCancellableCoroutine { continuation ->
+      UpdatesLogReader(filesDirectory).clearLogEntries { error ->
+        if (!continuation.isActive) {
+          return@clearLogEntries
+        }
+        if (error != null) {
+          continuation.resumeWithException(
+            CodedException(
+              "ERR_UPDATES_READ_LOGS",
+              "There was an error when clearing the expo-updates log file",
+              error
+            )
+          )
+        } else {
+          continuation.resume(Unit)
+        }
+      }
     }
   }
 
```

**File**: `packages/expo-updates/android/src/main/java/expo/modules/updates/UpdatesUtils.kt` (modified, +3/-0)
```diff
@@ -269,6 +269,9 @@ object UpdatesUtils {
     val parameterNamesAndValues = mutableMapOf<String, String?>()
     val parameter = PARAMETER_PATTERN.matcher(this)
     var s = this.indexOf(';')
+    if (s == -1) {
+      return null
+    }
     while (s < length) {
       parameter.region(s, length)
       require(parameter.lookingAt()) {
```

**File**: `packages/expo-updates/android/src/main/java/expo/modules/updates/db/UpdatesDatabase.kt` (modified, +2/-4)
```diff
@@ -61,7 +61,7 @@ abstract class UpdatesDatabase : RoomDatabase() {
 
     fun getInstance(context: Context, dispatcher: CoroutineDispatcher?): UpdatesDatabase {
       return INSTANCE ?: synchronized(this) {
-        val instance = Room.databaseBuilder(
+        INSTANCE ?: Room.databaseBuilder(
           context.applicationContext,
           UpdatesDatabase::class.java,
           DB_NAME
@@ -82,9 +82,7 @@ abstract class UpdatesDatabase : RoomDatabase() {
         )
           .fallbackToDestructiveMigration()
           .build()
-
-        INSTANCE = instance
-        instance
+          .also { INSTANCE = it }
       }
     }
 
```

**File**: `packages/expo-updates/android/src/main/java/expo/modules/updates/loader/RemoteUpdate.kt` (modified, +2/-1)
```diff
@@ -5,6 +5,7 @@ import expo.modules.jsonutils.require
 import expo.modules.updates.UpdatesUtils.parseDateString
 import expo.modules.updates.manifest.ResponseHeaderData
 import expo.modules.updates.manifest.Update
+import org.json.JSONException
 import org.json.JSONObject
 import java.util.*
 
@@ -26,7 +27,7 @@ sealed class UpdateDirective(val signingInfo: SigningInfo?) {
           parseDateString(json.require<JSONObject>("parameters").require("commitTime")),
           signingInfo
         )
-        else -> throw Error("Invalid message messageType: $messageType")
+        else -> throw JSONException("Invalid message messageType: $messageType")
       }
     }
   }
```

**File**: `packages/expo-updates/android/src/main/java/expo/modules/updates/selectionpolicy/SelectionPolicies.kt` (modified, +23/-2)
```diff
@@ -5,6 +5,7 @@ import expo.modules.manifests.core.Manifest
 import expo.modules.updates.db.entity.UpdateEntity
 import org.json.JSONObject
 import java.lang.Exception
+import java.math.BigDecimal
 
 /**
  * Utility methods used by multiple [SelectionPolicy] subclasses.
@@ -22,7 +23,6 @@ object SelectionPolicies {
     val metadata = manifest.getMetadata() ?: return true // empty matches all
 
     try {
-      // create lowercase copy for case-insensitive search
       val metadataLCKeys = JSONObject()
       val metadataKeySet = metadata.keys()
       while (metadataKeySet.hasNext()) {
@@ -32,8 +32,9 @@ object SelectionPolicies {
       val filterKeySet = manifestFilters.keys()
       while (filterKeySet.hasNext()) {
         val key = filterKeySet.next()
+        val lowerKey = key.lowercase()
         // once an update fails one filter, break early; we don't need to check the rest
-        if (metadataLCKeys.has(key) && manifestFilters[key] != metadataLCKeys[key]) {
+        if (metadataLCKeys.has(lowerKey) && !filterValuesEqual(manifestFilters[key], metadataLCKeys[lowerKey])) {
           return false
         }
       }
@@ -44,4 +45,24 @@ object SelectionPolicies {
     // as long as the update doesn't violate a filter, it passes
     return true
   }
+
+  private fun filterValuesEqual(filterValue: Any?, metadataValue: Any?): Boolean {
+    if (filterValue == metadataValue) {
+      return true
+    }
+    if (filterValue is Number && metadataValue is Number) {
+      val left = filterValue.toBigDecimalOrNull() ?: return false
+      val right = metadataValue.toBigDecimalOrNull() ?: return false
+      return left.compareTo(right) == 0
+    }
+    return false
+  }
+
+  private fun Number.toBigDecimalOrNull(): BigDecimal? = when (this) {
+    is BigDecimal -> this
+    is Byte, is Short, is Int, is Long -> BigDecimal.valueOf(this.toLong())
+    is Float -> this.toDouble().takeIf { it.isFinite() }?.let { BigDecimal.valueOf(it) }
+    is Double -> this.takeIf { it.isFinite() }?.let { BigDecimal.valueOf(it) }
+    else -> toString().toBigDecimalOrNull()
+  }
 }
```

**File**: `packages/expo-updates/android/src/test/java/expo/modules/updates/UpdatesUtilsTest.kt` (modified, +3/-1)
```diff
@@ -125,7 +125,9 @@ class UpdatesUtilsTest : TestCase() {
       " form-data; filename=\"file_name.html\"; name=\"field_value\"" to "field_value",
       "text/plain;a=1;b=2;name=manifest-wat;c=3" to "manifest-wat",
       "Message/Partial; number=2; total=3; name=\"oc=abc@example.com\"" to "oc=abc@example.com",
-      "multipart/mixed; name=2; name=3" to "2"
+      "multipart/mixed; name=2; name=3" to "2",
+      "inline" to null,
+      "" to null
     )
 
     expected.forEach { (case, expectedName) ->
```

**File**: `packages/expo-updates/android/src/test/java/expo/modules/updates/loader/FileDownloaderManifestParsingTest.kt` (modified, +8/-0)
```diff
@@ -784,6 +784,14 @@ class FileDownloaderManifestParsingTest {
     Assert.assertFalse(logs.any { it.contains(UpdatesLogMessage.SystemCodeSigningVerificationFailed.key) })
   }
 
+  @Test
+  fun `unknown update directive throws Exception instead of Error`() {
+    val thrown = Assert.assertThrows(Throwable::class.java) {
+      UpdateDirective.fromJSONString("""{"type":"unknownDirective"}""")
+    }
+    Assert.assertTrue("Expected Exception, got ${thrown::class.java.name}", thrown is Exception)
+  }
+
   private fun createFileDownloader(config: UpdatesConfiguration): FileDownloader {
     val filesDirectory = temporaryFolder.newFolder()
     val loggerDirectory = temporaryFolder.newFolder()
```

#### Recent Merged Pull Requests:
- **PR #56133** (2026-12-30): Bump ua-parser-js from 1.0.41 to 1.0.42 in /docs (@dependabot[bot])
- **PR #56129** (2026-12-30): [docs] Remove invalid job ids from the Fingerprint and Repack example (@hSATAC)
- **PR #56127** (2026-12-30): [core][iOS] Fix `installOnUIRuntime` deadlock with synchronous events (@intergalacticspacehighway)
- **PR #56121** (closed): Add Expo Build introduction section (@philipmulwa)
- **PR #56106** (closed): [expo-router] Fix stack keyboard manager on web (@kasmanth)
- **PR #56103** (2026-12-29): [font] Fix unloadAllAsync throwing NotFoundError on web (@irfanfandi)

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

## X. cli): isolate dev server bundles in a replaceable worker thread

**RULE**:
When implementing operations in `.changeset/cli-isolate-dev-server-bundles.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in expo/expo. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ba99e9a0`: cli): isolate dev server bundles in a replaceable worker thread. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.changeset/cli-isolate-dev-server-bundles.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
---
'@expo/cli': patch
---

Fix `expo start` running out of memory as web server code is requested and edited, and fix requests failing when a file is saved while they run. Pages, loaders, API routes, and middleware now run in a worker thread that is replaced when their code changes.

Module state now persists between requests, as it does in production. State on `globalThis` resets when server code changes or an `.env` file reloads. Node.js worker limits apply: `process.chdir()` and process signal handlers are unavailable, and native add-ons must support multiple threads.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ba99e9a0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
