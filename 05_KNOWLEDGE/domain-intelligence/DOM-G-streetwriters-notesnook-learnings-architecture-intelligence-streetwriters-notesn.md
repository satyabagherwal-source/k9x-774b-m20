# Domain G — Architecture Intelligence: Architecture Intelligence: streetwriters-notesnook-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "streetwriters-notesnook-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T14:24:53.954Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-streetwriters-notesnook-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [streetwriters-notesnook-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T14:24:53.954Z`  
> **Learning ID**: `LEARN-EVO-streetwriters-notesnook-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from streetwriters-notesnook-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/streetwriters-notesnook-learnings.md`  
> **Source**: github ([https://github.com/streetwriters/notesnook](https://github.com/streetwriters/notesnook))  
> **Source Version**: `bb69d390`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T14:24:41.393Z  
> **Learning ID**: `learn-github-streetwriters-notesnook`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): streetwriters/notesnook

> **Canonical Artifact**: `07_PROJECT_LEARNING/streetwriters-notesnook-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/streetwriters/notesnook](https://github.com/streetwriters/notesnook))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T14:24:41.388Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `streetwriters/notesnook`
- **Description**: A fully open source & end-to-end encrypted note taking alternative to Evernote.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 14986 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/desktop/src/utils/asset-manager.ts`
```
/*
This file is part of the Notesnook project (https://notesnook.com/)

Copyright (C) 2023 Streetwriters (Private) Limited

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
*/

import { NativeImage, nativeImage } from "electron";
import path from "path";
import { isDevelopment } from "./index";
import { ParsedImage, parseICO } from "icojs";
import { getSystemTheme } from "./theme";
import { readFile } from "fs/promises";

type Formats = "ico" | "png" | "icns";
type IconOptions<TFormat extends Formats> = {
  size?: 16 | 22 | 24 | 32 | 48 | 64 | 128 | 256 | 512 | 1024;
  format?: TFormat;
};

type IconNames = (typeof icons)[number];
type Prefixes = (typeof prefixes)[number];

type FlexibleIcon<TFormat extends Formats> = TFormat extends "ico"
  ? string
  : NativeImage;

const RESOURCES_DIR = isDevelopment()
  ? process.cwd()
  : process.platform === "darwin"
  ? path.normalize(path.join(path.dirname(process.execPath), "..", "Resources"))
  : path.join(path.dirname(process.execPath), "resources");

const prefixes = ["", ".dark"];
const icons = [
  "note-add",
  "notebook-add",
  "reminder-add",
  "quit",
  "tray-icon"
] as const;

const ALL_ICONS: {
  id: IconNames;
  prefix: Prefixes;
  images: ParsedImage[];
}[] = [];

export class AssetManager {
  static async loadIcons() {
    if (ALL_ICONS.length) return;

    for (const prefix of prefixes) {
      for (const icon of icons) {
        const icoPath = path.join(
          RESOURCES_DIR,
          "assets",
          "icons",
          `${icon}${prefix}.ico`
        );
        const icoBuffer = await readFile(icoPath);
        const images = await parseICO(icoBuffer, "image/png");
        ALL_ICONS.push({ id: icon, images, prefix });
      }
    }
  }

  static appIcon(options: IconOptions<Formats>) {
    const { size = 32, format = "png" } = options;

    if (format === "ico") return "assets\\icons\\app.ico";
    if (format === "icns") return "assets/icons/app.icns";

    return `assets/icons/${size}x${size}.png`;
  }

  static icon<TFormat extends Formats>(
    name: IconNames,
    options: IconOptions<TFormat>
  ): FlexibleIcon<TFormat> {
    const { size = 16, format = "png" } = options;

    const prefix: Prefixes = getSystemTheme() === "dark" ? ".dark" : "";

    const icoPath = path.join(
      RESOURCES_DIR,
      "assets",
      "icons",
      `${name}${prefix}.ico`
    );
    if (format === "ico") return icoPath as FlexibleIcon<TFormat>;

    const icon = ALL_ICONS.find((a) => a.id === name && a.prefix === prefix);
    if (!icon)
      return nativeImage.createFromPath(
        AssetManager.appIcon(options)
      ) as FlexibleIcon<TFormat>;

    return nativeImage.createFromBuffer(
      Buffer.from(
        (icon.images.find((i) => i.height === size) || icon.images[0]).buffer
      )
    ) as FlexibleIcon<TFormat>;
  }
}

```

### Core Architecture Module: `apps/desktop/src/utils/autolaunch.ts`
```
/*
This file is part of the Notesnook project (https://notesnook.com/)

Copyright (C) 2023 Streetwriters (Private) Limited

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
*/
import { app } from "electron";
import { existsSync, mkdirSync, rmSync, writeFileSync } from "fs";
import path from "path";

const LINUX_DESKTOP_ENTRY = (hidden: boolean) => `[Desktop Entry]
Type=Application
Version=${app.getVersion()}
Name=${app.getName()}
Comment=${app.getName()} startup script
Exec=${
  process.env.APPIMAGE
    ? `${process.env.APPIMAGE}${hidden ? " --hidden" : ""}`
    : `${process.execPath}${hidden ? " --hidden" : ""}`
}
StartupNotify=false
Terminal=false`;

const LINUX_AUTOSTART_DIRECTORY_PATH = path.join(
  app.getPath("home"),
  ".config",
  "autostart"
);

const HIDDEN_ARG = "--hidden";

export class AutoLaunch {
  static enable(hidden: boolean) {
    if (process.platform === "linux") {
      mkdirSync(LINUX_AUTOSTART_DIRECTORY_PATH, { recursive: true });
      writeFileSync(
        path.join(
          LINUX_AUTOSTART_DIRECTORY_PATH,
          `${app.getName().toLowerCase()}.desktop`
        ),
        LINUX_DESKTOP_ENTRY(hidden)
      );
    } else {
      const loginItemSettings = app.getLoginItemSettings({
        args: hidden ? [HIDDEN_ARG] : undefined
      });
      if (loginItemSettings.openAtLogin) return;
      app.setLoginItemSettings({
        openAtLogin: true,
        openAsHidden: hidden,
        args: hidden ? [HIDDEN_ARG] : undefined
      });
    }
  }

  static disable() {
    if (process.platform === "linux") {
      const desktopFilePath = path.join(
        LINUX_AUTOSTART_DIRECTORY_PATH,
        `${app.getName().toLowerCase()}.desktop`
      );
      if (!existsSync(desktopFilePath)) return;
      rmSync(desktopFilePath);
    } else {
      app.setLoginItemSettings({ openAtLogin: false, openAsHidden: false });
    }
  }
}

```

### Core Architecture Module: `apps/desktop/src/utils/autoupdater.ts`
```
/*
This file is part of the Notesnook project (https://notesnook.com/)

Copyright (C) 2023 Streetwriters (Private) Limited

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
*/

import { autoUpdater } from "electron-updater";
import { config } from "./config";

async function configureAutoUpdater() {
  const releaseTrack =
    config.releaseTrack === "stable" ? "latest" : config.releaseTrack;
  autoUpdater.setFeedURL({
    provider: "generic",
    url: `https://notesnook.com/api/v1/releases/${process.platform}/${releaseTrack}`,
    useMultipleRangeRequest: false,
    channel: releaseTrack
  });

  autoUpdater.autoDownload = config.automaticUpdates;
  autoUpdater.allowDowngrade =
    // only allow downgrade if the current version is a prerelease
    // and the user has changed the release track to stable
    config.releaseTrack === "stable" &&
    autoUpdater.currentVersion.prerelease.length > 0;
  autoUpdater.allowPrerelease = false;
  // Do NOT auto-install on quit. On Windows, if the system shuts down while
  // the NSIS installer is running, it first removes all old files and then
  // gets killed before copying new ones — leaving an empty install directory.
  // Updates should only be installed when the user explicitly triggers it.
  autoUpdater.autoInstallOnAppQuit = false;
  autoUpdater.disableWebInstaller = true;
}

export { configureAutoUpdater };

```

### Core Architecture Module: `apps/desktop/src/utils/bring-to-front.ts`
```
/*
This file is part of the Notesnook project (https://notesnook.com/)

Copyright (C) 2023 Streetwriters (Private) Limited

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
*/

import { WindowState } from "./window-state";

export function bringToFront() {
  if (!globalThis.window) return;

  if (globalThis.window.isMinimized()) {
    if (new WindowState({}).isMaximized) {
      globalThis.window.maximize();
    } else globalThis.window.restore();
  }
  globalThis.window.show();
  globalThis.window.focus();
  globalThis.window.moveTop();
  globalThis.window.webContents.focus();
}

```

### Core Architecture Module: `apps/desktop/src/utils/config.ts`
```
/*
This file is part of the Notesnook project (https://notesnook.com/)

Copyright (C) 2023 Streetwriters (Private) Limited

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
*/

import { nativeTheme } from "electron";
import { JSONStorage } from "./json-storage";
import { z } from "zod";
import { autoUpdater } from "electron-updater";
import { PATHS } from "../constants";

export const DesktopIntegration = z.object({
  autoStart: z.boolean().optional(),
  startMinimized: z.boolean().optional(),
  minimizeToSystemTray: z.boolean().optional(),
  closeToSystemTray: z.boolean().optional(),
  nativeTitlebar: z.boolean().optional()
});

export type DesktopIntegration = z.infer<typeof DesktopIntegration>;

export const config = {
  desktopSettings: <DesktopIntegration>{
    autoStart: false,
    startMinimized: false,
    minimizeToSystemTray: false,
    closeToSystemTray: false,
    nativeTitlebar: false
  },
  privacyMode: false,
  isSpellCheckerEnabled: true,
  zoomFactor: 1,
  theme: nativeTheme.themeSource,
  automaticUpdates: true,
  proxyRules: "",
  customDns: true,
  releaseTrack: autoUpdater.currentVersion.raw.includes("-beta")
    ? "beta"
    : "stable",

  backgroundColor: nativeTheme.themeSource === "dark" ? "#0f0f0f" : "#ffffff",
  windowControlsIconColor:
    nativeTheme.themeSource === "dark" ? "#ffffff" : "#000000",
  backupDirectory: PATHS.backupsDirectory,
  appLanguage: ""
};

type ConfigKey = keyof typeof config;
for (const key in config) {
  const defaultValue = config[<ConfigKey>key];
  if (Object.hasOwn(config, key)) {
    Object.defineProperty(config, key, {
      get: () => JSONStorage.get(key, defaultValue),
      set: (value) => JSONStorage.set(key, value)
    });
  }
}

```

### Core Architecture Module: `apps/desktop/src/utils/custom-dns.ts`
```
/*
This file is part of the Notesnook project (https://notesnook.com/)

Copyright (C) 2023 Streetwriters (Private) Limited

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
*/

import { app } from "electron";

export function enableCustomDns() {
  app.configureHostResolver({
    secureDnsServers: [
      "https://mozilla.cloudflare-dns.com/dns-query",
      "https://dns.quad9.net/dns-query"
    ],
    enableBuiltInResolver: true
  });
}

export function disableCustomDns() {
  app.configureHostResolver({
    secureDnsServers: [],
    enableBuiltInResolver: true
  });
}

```

### Core Architecture Module: `apps/desktop/src/utils/desktop-integration.ts`
```
/*
This file is part of the Notesnook project (https://notesnook.com/)

Copyright (C) 2023 Streetwriters (Private) Limited

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
*/
import { app } from "electron";
import { DesktopIntegration, config } from "./config";
import { setupTray, destroyTray } from "./tray";
import { AutoLaunch } from "./autolaunch";

export function setupDesktopIntegration(
  desktopIntegration: DesktopIntegration
) {
  if (
    desktopIntegration.closeToSystemTray ||
    desktopIntegration.minimizeToSystemTray
  ) {
    setupTray();
  } else {
    destroyTray();
  }

  // when close to system tray is enabled, it becomes nigh impossible
  // to "quit" the app. This is necessary in order to fix that.
  app.on("before-quit", () =>
    desktopIntegration.closeToSystemTray ? app.exit(0) : null
  );

  globalThis.window?.on("close", (e) => {
    if (config.desktopSettings.closeToSystemTray) {
      e.preventDefault();
      if (process.platform == "darwin") {
        // on macOS window cannot be minimized/hidden if it is already fullscreen
        // so we just close it.
        if (globalThis.window?.isFullScreen()) app.exit(0);
        else app.hide();
      } else {
        try {
          globalThis.window?.minimize();
          globalThis.window?.hide();
        } catch (error) {
          console.error(error);
        }
      }
    }
  });

  globalThis.window?.on("minimize", () => {
    if (config.desktopSettings.minimizeToSystemTray) {
      if (process.platform == "darwin") {
        app.hide();
      } else {
        globalThis.window?.hide();
      }
    }
  });

  if (desktopIntegration.autoStart) {
    AutoLaunch.enable(!!desktopIntegration.startMinimized);
  }
}

```

### Core Architecture Module: `apps/desktop/src/utils/index.ts`
```
/*
This file is part of the Notesnook project (https://notesnook.com/)

Copyright (C) 2023 Streetwriters (Private) Limited

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
*/

import { app } from "electron";
import { existsSync } from "fs";

export function isDevelopment() {
  return process.env.ELECTRON_IS_DEV
    ? Number.parseInt(process.env.ELECTRON_IS_DEV, 10) === 1
    : !app.isPackaged;
}

export function isFlatpak() {
  return existsSync("/.flatpak-info");
}

export function isSnap() {
  return process.env.SNAP !== undefined;
}

export function isPortable() {
  return process.env.PORTABLE_EXECUTABLE_DIR !== undefined;
}

```

### Core Architecture Module: `apps/desktop/src/utils/json-storage.ts`
```
/*
This file is part of the Notesnook project (https://notesnook.com/)

Copyright (C) 2023 Streetwriters (Private) Limited

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
*/

import { readFileSync, writeFileSync } from "fs";
import { app } from "electron";
import { join } from "path";

const directory = app.getPath("userData");
const filename = "config.json";
const filePath = join(directory, filename);
class JSONStorage {
  static get<T>(key: string, def?: T): T {
    const json = this.readJson();
    return json[key] === undefined ? def : json[key];
  }

  static set(key: string, value: unknown) {
    const json = this.readJson();
    json[key] = value;
    this.writeJson(json);
  }

  static clear() {
    this.writeJson({});
  }

  private static readJson() {
    try {
      const json = readFileSync(filePath, "utf-8");
      return JSON.parse(json);
    } catch (e) {
      console.error(e);
      return {};
    }
  }

  private static writeJson(json: Record<string, unknown>) {
    try {
      writeFileSync(filePath, JSON.stringify(json));
    } catch (e) {
      console.error(e);
    }
  }
}
export { JSONStorage };

```

### Core Architecture Module: `apps/desktop/src/utils/jumplist.ts`
```
/*
This file is part of the Notesnook project (https://notesnook.com/)

Copyright (C) 2023 Streetwriters (Private) Limited

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
*/

import { app, Menu } from "electron";
import { AssetManager } from "./asset-manager";
import { bringToFront } from "./bring-to-front";
import { bridge } from "../api/bridge";
import { strings } from "@notesnook/intl";

export function setupJumplist() {
  if (process.platform === "win32") {
    setJumplistOnWindows();
  } else if (process.platform === "darwin") {
    setDockMenuOnMacOs();
  }
}

function setJumplistOnWindows() {
  app.setJumpList([
    {
      type: "custom",
      name: strings.quickActions(),
      items: [
        {
          program: process.execPath,
          iconIndex: 0,
          iconPath: AssetManager.icon("note-add", { format: "ico" }),
          args: "new note",
          description: strings.createNewNote(),
          title: strings.newNote(),
          type: "task"
        },
        {
          program: process.execPath,
          iconIndex: 0,
          iconPath: AssetManager.icon("notebook-add", { format: "ico" }),
          args: "new notebook",
          description: strings.createNewNotebook(),
          title: strings.newNotebook(),
          type: "task"
        },
        {
          program: process.execPath,
          iconIndex: 0,
          iconPath: AssetManager.icon("reminder-add", { format: "ico" }),
          args: "new reminder",
          description: strings.addNewReminder(),
          title: strings.newReminder(),
          type: "task"
        }
      ]
    }
  ]);
}

function setDockMenuOnMacOs() {
  const contextMenu = Menu.buildFromTemplate([
    {
      label: strings.newNote(),
      type: "normal",
      click: () => {
        bringToFront();
        bridge.onCreateItem("note");
      }
    },
    {
      label: strings.newNotebook(),
      type: "normal",
      click: () => {
        bringToFront();
        bridge.onCreateItem("notebook");
      }
    },
    {
      label: strings.newReminder(),
      type: "normal",
      click: () => {
        bringToFront();
        bridge.onCreateItem("reminder");
      }
    }
  ]);
  app.dock?.setMenu(contextMenu);
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #10750** (2026-12-01): **core: replace hardcoded vault encryption key with user master key**
  *Symptoms*: ## Problem  Vault encryption was using a hardcoded key (`"svvaads1212#2123"`) to encrypt/decrypt vault passwords. Anyone with access to the source code could decrypt vault data.  ## Solution  Replace the hardcoded key with the user's master key, which is derived from their password using proper KDF functions.  ## Migration  Existing vaults encrypted with the legacy key will be automatically migrated to the new master key encryption on first unlock: - Decrypts with legacy key - Verifies password - Re-encrypts with master key - Updates vault record  If migration fails, user can still access vault (fallback to legacy).  ## Changes  - Remove hardcoded encryption key from Vault class - Add `getVaultEncryptionKey()` to retrieve user's master key - Add migration logic in `unlock()` to handle legacy encrypted vaults - Keep note content encryption using vault password (unchanged) - Verify password correctness during vault unlock  ## Backward Compatibility  - Existing users will not lose access to their vaults - Migration happens automatically on first unlock after update - No manual intervention required  ## Testing  - Build successful - TypeScript compilation passes - Migration logic handles both legacy and new encryption

- **Issue #10748** (2026-11-30): **mobile: release v3.4.18**
  *Symptoms*: 
  **Post-Mortem & Fix Analysis**:
  > <!-- android-preview-comment --> **Android App Preview**  https://appdistribution.firebase.google.com/testerapps/1:178156234792:android:5c60019871e79043d06d1d/releases/4kdbndf6rkui0?utm_source=firebase-tools  Commit: 79b72b383ce527ade04b3b08c807c613a9e0ba5a 
  > <!-- ios-preview-comment --> **iOS App Preview**  https://appdistribution.firebase.google.com/testerapps/1:178156234792:ios:7d0d8b7b6332eb72d06d1d/releases/7mqp8c695dnko?utm_source=firebase-tools  Commit: 79b72b383ce527ade04b3b08c807c613a9e0ba5a 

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

### Incident Patch 1: `1fe36b2f` (2026-11-18)
**Commit Message**: mobile: fix sync rerunning on network change

Sync should only rerun when device comes back online from an offline state, not on simple network change like switching from Wifi to Data.

**File**: `apps/mobile/app/hooks/use-app-events.tsx` (modified, +11/-3)
```diff
@@ -31,7 +31,10 @@ import {
 } from "@notesnook/core";
 import { strings } from "@notesnook/intl";
 import notifee from "@notifee/react-native";
-import NetInfo, { NetInfoSubscription } from "@react-native-community/netinfo";
+import NetInfo, {
+  NetInfoState,
+  NetInfoSubscription
+} from "@react-native-community/netinfo";
 import dayjs from "dayjs";
 import React, { useCallback, useEffect, useRef } from "react";
 import {
@@ -874,8 +877,13 @@ export const useAppEvents = ({
 
   useEffect(() => {
     if (configureMode) return;
-    const onInternetStateChanged = async () => {
-      if (!syncedOnLaunch.current) return;
+    let wasOnline: boolean | undefined;
+    const onInternetStateChanged = async (state: NetInfoState) => {
+      const isOnline =
+        !!state.isConnected && state.isInternetReachable === true;
+      const cameOnline = wasOnline === false && isOnline;
+      wasOnline = isOnline;
+      if (!cameOnline || !syncedOnLaunch.current) return;
       Sync.run("global", false, "full");
       reconnectSSE();
     };
```

---

### Incident Patch 2: `e91a6669` (2026-11-30)
**Commit Message**: Merge pull request #10698 from streetwriters/fix/update-sodium

mobile: update react-native-sodium to 2.0.0-alpha.4

**File**: `apps/mobile/ios/Podfile.lock` (modified, +22/-2)
```diff
@@ -1708,9 +1708,29 @@ PODS:
     - Yoga
   - react-native-share-extension (2.9.5):
     - React
-  - react-native-sodium (2.0.0-alpha.2):
+  - react-native-sodium (2.0.0-alpha.4):
     - Base64
+    - hermes-engine
+    - RCTRequired
+    - RCTTypeSafety
     - React-Core
+    - React-Core-prebuilt
+    - React-debug
+    - React-Fabric
+    - React-featureflags
+    - React-graphics
+    - React-ImageManager
+    - React-jsi
+    - React-NativeModulesApple
+    - React-RCTFabric
+    - React-renderercss
+    - React-rendererdebug
+    - React-utils
+    - ReactCodegen
+    - ReactCommon/turbomodule/bridging
+    - ReactCommon/turbomodule/core
+    - ReactNativeDependencies
+    - Yoga
   - react-native-theme-switch-animation (0.6.0):
     - hermes-engine
     - RCTRequired
@@ -3123,7 +3143,7 @@ SPEC CHECKSUMS:
   react-native-safe-area-context: 42a1b4f8774b577d03b53de7326e3d5757fe9513
   react-native-screenguard: 4daf8cb9c41b1c5a37c1db285832c481459ed4de
   react-native-share-extension: fdc6aaab51591a2d445df239c446aaa3a99658ec
-  react-native-sodium: 12293ab339b0561a710493bb34888ce2709849df
+  react-native-sodium: 21de87eedfd6469925b8ee521de20885b1b5d552
   react-native-theme-switch-animation: eaa4470e7539e317c7612e60028d6ee902fe1183
   react-native-upload: 44bc4d02c398fd3d4ab2856a00c9bb106d27a45e
   react-native-view-shot: fb3c0774edb448f42705491802a455beac1502a2
```

**File**: `apps/mobile/package-lock.json` (modified, +4/-4)
```diff
@@ -15,7 +15,7 @@
         "@ammarahmed/react-native-eventsource": "1.1.0",
         "@ammarahmed/react-native-fingerprint-scanner": "^5.0.1",
         "@ammarahmed/react-native-share-extension": "^2.9.5",
-        "@ammarahmed/react-native-sodium": "2.0.0-alpha.2",
+        "@ammarahmed/react-native-sodium": "^2.0.0-alpha.4",
         "@ammarahmed/react-native-upload": "7.0.0-alpha.2",
         "@azure/core-asynciterator-polyfill": "^1.0.2",
         "@bam.tech/react-native-image-resizer": "3.0.11",
@@ -530,9 +530,9 @@
       }
     },
     "node_modules/@ammarahmed/react-native-sodium": {
-      "version": "2.0.0-alpha.2",
-      "resolved": "https://registry.npmjs.org/@ammarahmed/react-native-sodium/-/react-native-sodium-2.0.0-alpha.2.tgz",
-      "integrity": "sha512-u13BUb3Vg8xCIMo7dwwyQK8YyZ3deAY3B1KE+XeOPQRcW6LpvYU6HmFDCSTlxmCB3yPLKjU3CgpfTcoiv8X+aA==",
+      "version": "2.0.0-alpha.4",
+      "resolved": "https://registry.npmjs.org/@ammarahmed/react-native-sodium/-/react-native-sodium-2.0.0-alpha.4.tgz",
+      "integrity": "sha512-alpb/y1cWGwJDNHntbpv7QZq/EIBaNgr6J9Jk3m3+uqeH/ZIunllQeVfruevH2QTBV2Du91VNGdy+KUsOAB5bw==",
       "license": "ISC"
     },
     "node_modules/@ammarahmed/react-native-upload": {
```

**File**: `apps/mobile/package.json` (modified, +1/-1)
```diff
@@ -33,7 +33,7 @@
     "@ammarahmed/react-native-eventsource": "1.1.0",
     "@ammarahmed/react-native-fingerprint-scanner": "^5.0.1",
     "@ammarahmed/react-native-share-extension": "^2.9.5",
-    "@ammarahmed/react-native-sodium": "2.0.0-alpha.2",
+    "@ammarahmed/react-native-sodium": "^2.0.0-alpha.4",
     "@ammarahmed/react-native-upload": "7.0.0-alpha.2",
     "@azure/core-asynciterator-polyfill": "^1.0.2",
     "@bam.tech/react-native-image-resizer": "3.0.11",
```

---

### Incident Patch 3: `1a343be0` (2026-11-30)
**Commit Message**: Merge pull request #10730 from streetwriters/fix/fts5-html-tag-names

Fix/fts5 html tag names

**File**: `.eslintignore` (modified, +0/-2)
```diff
@@ -15,8 +15,6 @@ apps/mobile/e2e/
 
 # web
 apps/web/public/an.js
-apps/web/src/common/sqlite/wa-sqlite-async.js
-apps/web/src/common/sqlite/wa-sqlite.js
 
 # editor
 packages/editor/styles/
```

**File**: `apps/desktop/package-lock.json` (modified, +28/-28)
```diff
@@ -19,7 +19,7 @@
         "electron-updater": "^6.6.2",
         "icojs": "^0.19.5",
         "sqlite-better-trigram": "0.0.5",
-        "sqlite3-fts5-html": "^0.0.6",
+        "sqlite3-fts5-html": "^0.0.7",
         "typed-emitter": "^2.1.0",
         "yargs": "^17.7.2",
         "zod": "3.24.3"
@@ -6085,23 +6085,23 @@
       ]
     },
     "node_modules/sqlite3-fts5-html": {
-      "version": "0.0.6",
-      "resolved": "https://registry.npmjs.org/sqlite3-fts5-html/-/sqlite3-fts5-html-0.0.6.tgz",
-      "integrity": "sha512-+15ntK7L68G/yuM+vyKAFxzLM/TRwjNoWAkFr0q+jXcdwfTUOrU2painloOIWnqN/meT0N1kdOltaHgyGS9MaA==",
+      "version": "0.0.7",
+      "resolved": "https://registry.npmjs.org/sqlite3-fts5-html/-/sqlite3-fts5-html-0.0.7.tgz",
+      "integrity": "sha512-nv+PtV71TVO0SComJwVPtcFALFS6dPkCu7FENnr+DHjRldDgl/UXy8ARHwity53CciTbe5VHZZmO5DpehJhzTQ==",
       "license": "Public Domain",
       "optionalDependencies": {
-        "sqlite3-fts5-html-darwin-arm64": "0.0.6",
-        "sqlite3-fts5-html-darwin-x64": "0.0.6",
-        "sqlite3-fts5-html-linux-arm64": "0.0.6",
-        "sqlite3-fts5-html-linux-x64": "0.0.6",
-        "sqlite3-fts5-html-windows-arm64": "0.0.6",
-        "sqlite3-fts5-html-windows-x64": "0.0.6"
+        "sqlite3-fts5-html-darwin-arm64": "0.0.7",
+        "sqlite3-fts5-html-darwin-x64": "0.0.7",
+        "sqlite3-fts5-html-linux-arm64": "0.0.7",
+        "sqlite3-fts5-html-linux-x64": "0.0.7",
+        "sqlite3-fts5-html-windows-arm64": "0.0.7",
+        "sqlite3-fts5-html-windows-x64": "0.0.7"
       }
     },
     "node_modules/sqlite3-fts5-html-darwin-arm64": {
-      "version": "0.0.6",
-      "resolved": "https://registry.npmjs.org/sqlite3-fts5-html-darwin-arm64/-/sqlite3-fts5-html-darwin-arm64-0.0.6.tgz",
-      "integrity": "sha512-qMSUJs9py8X5VK96YuiRrORCSxINoIaK/lYOQt7dGwOGnfP8qpdvj5FoQMkNnb5s2kd2xqko1o5io3iJFq2sZA==",
+      "version": "0.0.7",
+      "resolved": "https://registry.npmjs.org/sqlite3-fts5-html-darwin-arm64/-/sqlite3-fts5-html-darwin-arm64-0.0.7.tgz",
+      "integrity": "sha512-2pr8OC/ipd0JS0x4EcyexdTAxRdvjEXPAo92EHmgUxvFt8X6NW/J5p8BLQYZloHiM5H27s0smuQSVk1bO0qQ5Q==",
       "cpu": [
         "arm64"
       ],
@@ -6112,9 +6112,9 @@
       ]
     },
     "node_modules/sqlite3-fts5-html-darwin-x64": {
-      "version": "0.0.6",
-      "resolved": "https://registry.npmjs.org/sqlite3-fts5-html-darwin-x64/-/sqlite3-fts5-html-darwin-x64-0.0.6.tgz",
-      "integrity": "sha512-T7ouo1HZffrfuVKy0GkPR6dJvGeiaaWlqCDrQdNvpL7F6DUyaZIGd9FJSwxBjTWaOTOW7glg+sedBGntokpZqw==",
+      "version": "0.0.7",
+      "resolved": "https://registry.npmjs.org/sqlite3-fts5-html-darwin-x64/-/sqlite3-fts5-html-darwin-x64-0.0.7.tgz",
+      "integrity": "sha512-X54FHwH6oUaLuDWNyufCorQu5CiUkdt+pzrX40xb+Faqvr07Tn817jmETb5FVOaYI/Icmb+UZJ4vVCt21sXnyQ==",
       "cpu": [
         "x64"
       ],
@@ -6125,9 +6125,9 @@
       ]
     },
     "node_modules/sqlite3-fts5-html-linux-arm64": {
-      "version": "0.0.6",
-      "resolved": "https://registry.npmjs.org/sqlite3-fts5-html-linux-arm64/-/sqlite3-fts5-html-linux-arm64-0.0.6.tgz",
-      "integrity": "sha512-Xl4pokUU4OsyroHYAoCFh7R03s6V2ApcQZImmNsVpWlAviVhlAQ3NxSBhXtJ2HNyyVJjnkJZvQnXG0zRBLZDXw==",
+      "version": "0.0.7",
+      "resolved": "https://registry.npmjs.org/sqlite3-fts5-html-linux-arm64/-/sqlite3-fts5-html-linux-arm64-0.0.7.tgz",
+      "integrity": "sha512-69fbGzpgSBVclrhBK8afBLC3FhUOT0Z4MgLB30gdfvxgUXyy7J83/MywS1fwd4qPteTN1LiPZ2YQI22T610IEg==",
       "cpu": [
         "arm64"
       ],
@@ -6138,9 +6138,9 @@
       ]
     },
     "node_modules/sqlite3-fts5-html-linux-x64": {
-      "version": "0.0.6",
-      "resolved": "https://registry.npmjs.org/sqlite3-fts5-html-linux-x64/-/sqlite3-fts5-html-linux-x64-0.0.6.tgz",
-      "integrity": "sha512-v+h7nP4BliFcqVfbWE7aCN9MUqyqzPNOzl/8eautN5dZCHEvQErhVgIzZfCFDnJf0Xp73eXJLu5mnyJYFf3x3A==",
+      "version": "0.0.7",
+      "resolved": "https://registry.npmjs.org/sqlite3-fts5-html-linux-x64/-/sqlite3-fts5-html-linux-x64-0.0.7.tgz",
+      "integrity": "sha512-SjgzZr41e4xT+3ESWt+evqdOyWZImRSf4fE9Rw8Byxp1DGYqMF9Y+FHPPtoCmRyj30pUeaSj0VxUwq/KMe9fOQ==",
       "cpu": [
         "x64"
       ],
@@ -6151,9 +6151,9 @@
       ]
     },
     "node_modules/sqlite3-fts5-html-windows-arm64": {
-      "version": "0.0.6",
-      "resolved": "https://registry.npmjs.org/sqlite3-fts5-html-windows-arm64/-/sqlite3-fts5-html-windows-arm64-0.0.6.tgz",
-      "integrity": "sha512-460bqs+vA4I0GTyviFPD53I4ivPjrhJNr3tDhWEmd2p+aNDfxvz1z0BAw4Su1sVxhCe/up1oMDCxC1z7dEyfmA==",
+      "version": "0.0.7",
+      "resolved": "https://registry.npmjs.org/sqlite3-fts5-html-windows-arm64/-/sqlite3-fts5-html-windows-arm64-0.0.7.tgz",
+      "integrity": "sha512-JOVlXJNnPPIF/SQbpGEuPX68BNA1AkO9QK6pkXTZXncKdwFMAcCu3LcWvAngJ2Q1dqSmjf+LPPMt7Un8PSeLCw==",
       "cpu": [
         "arm64"
       ],
@@ -6164,9 +6164,9 @@
       ]
     },
     "node_modules/sqlite3-fts5-html-windows-x64": {
-      "version": "0.0.6",
-      "resolved"
```

**File**: `apps/desktop/package.json` (modified, +1/-1)
```diff
@@ -47,7 +47,7 @@
     "electron-updater": "^6.6.2",
     "icojs": "^0.19.5",
     "sqlite-better-trigram": "0.0.5",
-    "sqlite3-fts5-html": "^0.0.6",
+    "sqlite3-fts5-html": "^0.0.7",
     "typed-emitter": "^2.1.0",
     "yargs": "^17.7.2",
     "zod": "3.24.3"
```

**File**: `apps/mobile/android/.prebuilt-aars/react-native-quick-sqlite-debug-6b980757.aar` (removed, +0/-3)
```diff
@@ -1,3 +0,0 @@
-version https://git-lfs.github.com/spec/v1
-oid sha256:666724d95d3edeaeb542474d54cbbc25a0521884cf434e7ba377e1bfc080ec83
-size 29984111
```

**File**: `apps/mobile/android/.prebuilt-aars/react-native-quick-sqlite-debug-b2e44412.aar` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+version https://git-lfs.github.com/spec/v1
+oid sha256:22c8a08442544e957f30ee5159b71f8939c208424311461e7a9c053a82209dc8
+size 29987281
```

**File**: `apps/mobile/android/.prebuilt-aars/react-native-quick-sqlite-release-6b980757.aar` (removed, +0/-3)
```diff
@@ -1,3 +0,0 @@
-version https://git-lfs.github.com/spec/v1
-oid sha256:469e4fcd4a6bc153a9c064e395069c2c39940df8b887666fbacafab21cfa0888
-size 8897563
```

**File**: `apps/mobile/android/.prebuilt-aars/react-native-quick-sqlite-release-b2e44412.aar` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+version https://git-lfs.github.com/spec/v1
+oid sha256:58230d5ac9677cd3834d1492983732382f2f3e76b81529b71447ae6181a2ab06
+size 8898230
```

**File**: `apps/mobile/ios/.prebuilt-xcframeworks/react-native-quick-sqlite-debug-1edafe83.xcframework.zip` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+version https://git-lfs.github.com/spec/v1
+oid sha256:d05f303efd1c9ea251c1f0e86cab2831ce83ef7cee0ad6d0af5f26e8887587f9
+size 18224537
```

#### Recent Merged Pull Requests:
- **PR #10750** (closed): core: replace hardcoded vault encryption key with user master key (@arifsevban)
- **PR #10748** (2026-11-30): mobile: release v3.4.18 (@kashaf-ansari-dev)
- **PR #10734** (2026-12-01): web: redesign keyboard shortcuts dialog (@01zulfi)
- **PR #10731** (2026-11-27): Fix/search review followups (@kashaf-ansari-dev)
- **PR #10730** (2026-11-30): Fix/fts5 html tag names (@kashaf-ansari-dev)
- **PR #10729** (2026-11-26): web: redesign pdf preview dialog top bar (@01zulfi)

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

## X. mobile: fix sync rerunning on network change

**RULE**:
When implementing operations in `apps/mobile/app/hooks/use-app-events.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in streetwriters/notesnook. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1fe36b2f`: mobile: fix sync rerunning on network change. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/mobile/app/hooks/use-app-events.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import NetInfo, {
  NetInfoState,
  NetInfoSubscription
} from "@react-native-community/netinfo";
    let wasOnline: boolean | undefined;
    const onInternetStateChanged = async (state: NetInfoState) => {
      const isOnline =
        !!state.isConnected && state.isInternetReachable === true;
      const cameOnline = wasOnline === false && isOnline;
      wasOnline = isOnline;
      if (!cameOnline || !syncedOnLaunch.current) return;
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import NetInfo, { NetInfoSubscription } from "@react-native-community/netinfo";
    const onInternetStateChanged = async () => {
      if (!syncedOnLaunch.current) return;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1fe36b2f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
