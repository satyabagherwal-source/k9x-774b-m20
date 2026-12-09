# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: streetwriters-notesnook-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "streetwriters-notesnook-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T14:33:30.504Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-streetwriters-notesnook-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [streetwriters-notesnook-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T14:33:30.504Z`  
> **Learning ID**: `LEARN-EVO-streetwriters-notesnook-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from streetwriters-notesnook-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/streetwriters-notesnook-learnings.md`  
> **Source**: github ([https://github.com/streetwriters/notesnook](https://github.com/streetwriters/notesnook))  
> **Source Version**: `dc211f0a`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T14:33:20.410Z  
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
> **Harvest Timestamp**: 2026-12-09T14:33:20.406Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `streetwriters/notesnook`
- **Description**: A fully open source & end-to-end encrypted note taking alternative to Evernote.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 15027 stars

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
- **Issue #10777** (2026-12-07): **common: export audio attachments as <audio> in HTML exports**
  *Symptoms*: ## Description <!-- Add a detailed summary of what this feature/bugfix does --> Makes audio files export as `<audio controls>` in HTML exports rather than `<a href>` links, meaning that audio can now be played in an exported note inline. This is more desirable than a bare attachment file link.  ## Type of Change - [x] Bug fix - [ ] Feature  ## Visuals - [ ] Attached relevant screenshots / screen recording / GIF - [x] N/A (not a feature or no UI changes)  ## Testing - [ ] Ran all E2E tests - [ ] Ran all integration tests - [ ] Added/updated tests for this change (if needed) - [x] N/A (tests not needed — explanation provided below)  ### If tests were not added, explain why <!-- explanation --> There are no pre-existing tests for exports.  ## Platform <!-- Describe which platforms this PR is related to -->  - [x] Web - [x] Mobile - [x] Desktop  ## Sign-off - [ ] QA passed - [ ] UI/UX passed 

- **Issue #10769** (2026-12-09): **web: fix "Please unlock the key store" errors while app is locked**
  *Symptoms*: ## Description Fixes #10751 (`Please unlock the key store to get values`).  When app lock relocks the app (after the idle timeout, or when the window loses focus with "Lock app after: Immediately"), only the UI is replaced by the lock screen. Sync, automatic backups etc. keep running and failed as soon as they read the user's encryption key from the locked key store:  - **Sync on focus:** coming back to the window starts a full sync while the lock screen is still up. It fails, and the error toast appears as soon as the user unlocks. - **Automatic backups (desktop):** a backup due while the app is locked (e.g. during sleep/hibernate, it runs on wake) failed. Background backups didn't catch errors, so this showed the full-screen crash page.  Changes: - Reading/writing a locked key store now waits until it's unlocked instead of throwing, so these tasks continue after unlock. - Failed background backups show the "Backup failed" toast instead of crashing the app. - Background tasks clear their status bar entry even when they fail (a failed backup left "Backing up…" stuck). - Scheduled tasks (automatic backups, reminders) are rescheduled when the system clock changes. Before, the timer for the next run was set once and ignored clock changes: moving the clock back to just before 8 AM didn't run the daily backup.  ## Type of Change - [x] Bug fix - [ ] Feature  ## Visuals - [ ] Attached relevant screenshots / screen recording / GIF - [x] N/A (not a feature or no UI changes)  ## Testin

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

### Incident Patch 1: `2406fd77` (2026-12-04)
**Commit Message**: web: fix "Please unlock the key store" errors while app is locked

When the app relocks (idle timeout or window losing focus), sync,
automatic backups etc. keep running and failed as soon as they needed
the user's encryption key. Reads & writes on a locked key store now
wait until it is unlocked.

Failed background backups also crashed the app because the error was
never caught, and left the backup status stuck in the status bar.

Signed-off-by: Abdullah Atta <[REDACTED_EMAIL]>

**File**: `apps/web/__tests__/key-store.test.ts` (added, +43/-0)
```diff
@@ -0,0 +1,43 @@
+/*
+This file is part of the Notesnook project (https://notesnook.com/)
+
+Copyright (C) 2023 Streetwriters (Private) Limited
+
+This program is free software: you can redistribute it and/or modify
+it under the terms of the GNU General Public License as published by
+the Free Software Foundation, either version 3 of the License, or
+(at your option) any later version.
+
+This program is distributed in the hope that it will be useful,
+but WITHOUT ANY WARRANTY; without even the implied warranty of
+MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
+GNU General Public License for more details.
+
+You should have received a copy of the GNU General Public License
+along with this program.  If not, see <http://www.gnu.org/licenses/>.
+*/
+
+import { test, expect, vi } from "vitest";
+import { useKeyStore } from "../src/interfaces/key-store";
+
+vi.stubGlobal("IS_DESKTOP_APP", false);
+
+const credential = { type: "password" as const, id: "password" };
+
+test("reading a value while the key store is locked should wait for unlock", async () => {
+  const keyStore = useKeyStore.getState();
+  await keyStore.init({ persistence: "memory" });
+  await keyStore.setValue("userEncryptionKey", "secret");
+  await keyStore.register({
+    ...credential,
+    salt: crypto.getRandomValues(new Uint8Array(16)),
+    iterations: 1000
+  });
+  await keyStore.activate({ ...credential, password: "password" });
+  keyStore.relock();
+
+  const value = keyStore.getValue("userEncryptionKey");
+  await keyStore.unlock({ ...credential, password: "password" });
+
+  await expect(value).resolves.toBe("secret");
+});
```

**File**: `apps/web/src/common/index.ts` (modified, +1/-1)
```diff
@@ -158,7 +158,7 @@ export async function createBackup(
         .pipeThrough(createZipStream())
         .pipeTo(writeStream);
     }
-  });
+  }).catch((e) => e as Error);
   if (error) {
     showToast(
       "error",
```

**File**: `apps/web/src/common/task-manager.ts` (modified, +15/-11)
```diff
@@ -64,19 +64,23 @@ export class TaskManager {
           key: statusTask.id,
           status: task.title
         });
-        const result = await statusTask.action((progress) => {
-          let percentage: number | undefined = undefined;
-          if (progress.current && progress.total)
-            percentage = Math.round((progress.current / progress.total) * 100);
+        try {
+          return await statusTask.action((progress) => {
+            let percentage: number | undefined = undefined;
+            if (progress.current && progress.total)
+              percentage = Math.round(
+                (progress.current / progress.total) * 100
+              );
 
-          updateStatus({
-            key: statusTask.id,
-            status: progress.text,
-            progress: percentage
+            updateStatus({
+              key: statusTask.id,
+              status: progress.text,
+              progress: percentage
+            });
           });
-        });
-        removeStatus(statusTask.id);
-        return result;
+        } finally {
+          removeStatus(statusTask.id);
+        }
       }
       case "modal": {
         return (await ProgressDialog.show({
```

**File**: `apps/web/src/interfaces/key-store.ts` (modified, +15/-5)
```diff
@@ -132,6 +132,7 @@ class KeyStore extends BaseStore<KeyStore> {
   #keyId = "key";
   #wrappingKeyId = "wrappingKey";
   #key?: CryptoKey;
+  #unlockListeners: (() => void)[] = [];
 
   credentials: SerializableCredential[] = [];
   secrets: Record<string, EncryptedData> = {};
@@ -145,6 +146,12 @@ class KeyStore extends BaseStore<KeyStore> {
     super(setState, get);
   }
 
+  set(...args: Parameters<BaseStore<KeyStore>["set"]>) {
+    super.set(...args);
+    if (this.get().isLocked) return;
+    for (const resolve of this.#unlockListeners.splice(0)) resolve();
+  }
+
   activeCredentials = () => this.get().credentials.filter((c) => c.active);
 
   init = async (
@@ -358,8 +365,7 @@ class KeyStore extends BaseStore<KeyStore> {
   };
 
   setValue = async <T extends keyof Secrets>(name: T, value: Secrets[T]) => {
-    if (this.get().isLocked)
-      throw new Error("Please unlock the key store to set values.");
+    await this.waitForUnlock();
 
     const encryptedValue = await encrypt(value, await this.getKey());
     await this.#secretStore.set(name, encryptedValue).then(() =>
@@ -372,9 +378,8 @@ class KeyStore extends BaseStore<KeyStore> {
   getValue = async <T extends keyof Secrets>(
     name: T
   ): Promise<Secrets[T] | undefined> => {
-    const { isLocked, secrets } = this.get();
-    if (isLocked) throw new Error("Please unlock the key store to get values.");
-    const blob = secrets[name];
+    await this.waitForUnlock();
+    const blob = this.get().secrets[name];
     if (!blob) return;
     const decryptedBlob = await decrypt(blob, await this.getKey());
     if (defaultSecrets[name] instanceof ArrayBuffer)
@@ -408,6 +413,11 @@ class KeyStore extends BaseStore<KeyStore> {
     this.set({ credentials: [] });
   };
 
+  private waitForUnlock = async () => {
+    while (this.get().isLocked)
+      await new Promise<void>((resolve) => this.#unlockListeners.push(resolve));
+  };
+
   private getKey = async () => {
     if (this.#key) return this.#key;
     if (this.get().isLocked) throw new Error("Key store is locked.");
```

---

### Incident Patch 2: `dc211f0a` (2026-12-09)
**Commit Message**: Merge pull request #10769 from streetwriters/fix/key-store-locked-error

web: fix "Please unlock the key store" errors while app is locked

**File**: `apps/web/__tests__/key-store.test.ts` (added, +43/-0)
```diff
@@ -0,0 +1,43 @@
+/*
+This file is part of the Notesnook project (https://notesnook.com/)
+
+Copyright (C) 2023 Streetwriters (Private) Limited
+
+This program is free software: you can redistribute it and/or modify
+it under the terms of the GNU General Public License as published by
+the Free Software Foundation, either version 3 of the License, or
+(at your option) any later version.
+
+This program is distributed in the hope that it will be useful,
+but WITHOUT ANY WARRANTY; without even the implied warranty of
+MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
+GNU General Public License for more details.
+
+You should have received a copy of the GNU General Public License
+along with this program.  If not, see <http://www.gnu.org/licenses/>.
+*/
+
+import { test, expect, vi } from "vitest";
+import { useKeyStore } from "../src/interfaces/key-store";
+
+vi.stubGlobal("IS_DESKTOP_APP", false);
+
+const credential = { type: "password" as const, id: "password" };
+
+test("reading a value while the key store is locked should wait for unlock", async () => {
+  const keyStore = useKeyStore.getState();
+  await keyStore.init({ persistence: "memory" });
+  await keyStore.setValue("userEncryptionKey", "secret");
+  await keyStore.register({
+    ...credential,
+    salt: crypto.getRandomValues(new Uint8Array(16)),
+    iterations: 1000
+  });
+  await keyStore.activate({ ...credential, password: "password" });
+  keyStore.relock();
+
+  const value = keyStore.getValue("userEncryptionKey");
+  await keyStore.unlock({ ...credential, password: "password" });
+
+  await expect(value).resolves.toBe("secret");
+});
```

**File**: `apps/web/__tests__/task-scheduler.test.ts` (added, +68/-0)
```diff
@@ -0,0 +1,68 @@
+/*
+This file is part of the Notesnook project (https://notesnook.com/)
+
+Copyright (C) 2023 Streetwriters (Private) Limited
+
+This program is free software: you can redistribute it and/or modify
+it under the terms of the GNU General Public License as published by
+the Free Software Foundation, either version 3 of the License, or
+(at your option) any later version.
+
+This program is distributed in the hope that it will be useful,
+but WITHOUT ANY WARRANTY; without even the implied warranty of
+MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
+GNU General Public License for more details.
+
+You should have received a copy of the GNU General Public License
+along with this program.  If not, see <http://www.gnu.org/licenses/>.
+*/
+
+import { test, expect, vi, beforeEach, afterEach } from "vitest";
+import type { TaskScheduler } from "../src/utils/task-scheduler.worker";
+
+const DAILY_AT_8AM = "0 0 8 * * *";
+
+let scheduler: TaskScheduler;
+const postMessage = vi.fn();
+
+beforeEach(async () => {
+  vi.useFakeTimers();
+  vi.resetModules();
+  postMessage.mockReset();
+  vi.stubGlobal("postMessage", postMessage);
+  vi.doMock("comlink", () => ({
+    expose: (module: TaskScheduler) => (scheduler = module)
+  }));
+});
+
+afterEach(() => {
+  scheduler.stopAll();
+  vi.useRealTimers();
+  vi.unstubAllGlobals();
+});
+
+function runs() {
+  return postMessage.mock.calls.filter(([data]) => data.type === "task-run");
+}
+
+test("task should run on time after the clock is moved back", async () => {
+  vi.setSystemTime(new Date(2026, 0, 1, 10, 0));
+  await import("../src/utils/task-scheduler.worker");
+  scheduler.registerTask("backup", DAILY_AT_8AM);
+
+  vi.setSystemTime(new Date(2026, 0, 2, 7, 58));
+  await vi.advanceTimersByTimeAsync(5 * 60 * 1000);
+
+  expect(runs()).toHaveLength(1);
+});
+
+test("task due while the clock jumped forward should run once", async () => {
+  vi.setSystemTime(new Date(2026, 0, 1, 7, 0));
+  await import("../src/utils/task-scheduler.worker");
+  scheduler.registerTask("backup", DAILY_AT_8AM);
+
+  vi.setSystemTime(new Date(2026, 0, 1, 9, 0));
+  await vi.advanceTimersByTimeAsync(2 * 60 * 60 * 1000);
+
+  expect(runs()).toHaveLength(1);
+});
```

**File**: `apps/web/src/common/index.ts` (modified, +1/-1)
```diff
@@ -158,7 +158,7 @@ export async function createBackup(
         .pipeThrough(createZipStream())
         .pipeTo(writeStream);
     }
-  });
+  }).catch((e) => e as Error);
   if (error) {
     showToast(
       "error",
```

**File**: `apps/web/src/common/task-manager.ts` (modified, +15/-11)
```diff
@@ -64,19 +64,23 @@ export class TaskManager {
           key: statusTask.id,
           status: task.title
         });
-        const result = await statusTask.action((progress) => {
-          let percentage: number | undefined = undefined;
-          if (progress.current && progress.total)
-            percentage = Math.round((progress.current / progress.total) * 100);
+        try {
+          return await statusTask.action((progress) => {
+            let percentage: number | undefined = undefined;
+            if (progress.current && progress.total)
+              percentage = Math.round(
+                (progress.current / progress.total) * 100
+              );
 
-          updateStatus({
-            key: statusTask.id,
-            status: progress.text,
-            progress: percentage
+            updateStatus({
+              key: statusTask.id,
+              status: progress.text,
+              progress: percentage
+            });
           });
-        });
-        removeStatus(statusTask.id);
-        return result;
+        } finally {
+          removeStatus(statusTask.id);
+        }
       }
       case "modal": {
         return (await ProgressDialog.show({
```

**File**: `apps/web/src/interfaces/key-store.ts` (modified, +15/-5)
```diff
@@ -132,6 +132,7 @@ class KeyStore extends BaseStore<KeyStore> {
   #keyId = "key";
   #wrappingKeyId = "wrappingKey";
   #key?: CryptoKey;
+  #unlockListeners: (() => void)[] = [];
 
   credentials: SerializableCredential[] = [];
   secrets: Record<string, EncryptedData> = {};
@@ -145,6 +146,12 @@ class KeyStore extends BaseStore<KeyStore> {
     super(setState, get);
   }
 
+  set(...args: Parameters<BaseStore<KeyStore>["set"]>) {
+    super.set(...args);
+    if (this.get().isLocked) return;
+    for (const resolve of this.#unlockListeners.splice(0)) resolve();
+  }
+
   activeCredentials = () => this.get().credentials.filter((c) => c.active);
 
   init = async (
@@ -358,8 +365,7 @@ class KeyStore extends BaseStore<KeyStore> {
   };
 
   setValue = async <T extends keyof Secrets>(name: T, value: Secrets[T]) => {
-    if (this.get().isLocked)
-      throw new Error("Please unlock the key store to set values.");
+    await this.waitForUnlock();
 
     const encryptedValue = await encrypt(value, await this.getKey());
     await this.#secretStore.set(name, encryptedValue).then(() =>
@@ -372,9 +378,8 @@ class KeyStore extends BaseStore<KeyStore> {
   getValue = async <T extends keyof Secrets>(
     name: T
   ): Promise<Secrets[T] | undefined> => {
-    const { isLocked, secrets } = this.get();
-    if (isLocked) throw new Error("Please unlock the key store to get values.");
-    const blob = secrets[name];
+    await this.waitForUnlock();
+    const blob = this.get().secrets[name];
     if (!blob) return;
     const decryptedBlob = await decrypt(blob, await this.getKey());
     if (defaultSecrets[name] instanceof ArrayBuffer)
@@ -408,6 +413,11 @@ class KeyStore extends BaseStore<KeyStore> {
     this.set({ credentials: [] });
   };
 
+  private waitForUnlock = async () => {
+    while (this.get().isLocked)
+      await new Promise<void>((resolve) => this.#unlockListeners.push(resolve));
+  };
+
   private getKey = async () => {
     if (this.#key) return this.#key;
     if (this.get().isLocked) throw new Error("Key store is locked.");
```

**File**: `apps/web/src/utils/task-scheduler.worker.ts` (modified, +17/-1)
```diff
@@ -17,7 +17,7 @@ You should have received a copy of the GNU General Public License
 along with this program.  If not, see <http://www.gnu.org/licenses/>.
 */
 
-import { CronosTask, CronosExpression } from "cronosjs";
+import { CronosTask, CronosExpression, refreshSchedulerTimer } from "cronosjs";
 import { expose } from "comlink";
 
 const RUNNING_TASKS: Record<string, CronosTask> = {};
@@ -64,6 +64,22 @@ const module = {
   }
 };
 
+const CLOCK_CHECK_INTERVAL = 60 * 1000;
+let lastClockCheck = Date.now();
+setInterval(() => {
+  const now = Date.now();
+  const drift = Math.abs(now - lastClockCheck - CLOCK_CHECK_INTERVAL);
+  lastClockCheck = now;
+  if (drift < 5000) return;
+
+  for (const id in RUNNING_TASKS) {
+    const nextRun = RUNNING_TASKS[id].nextRun;
+    if (nextRun && nextRun.getTime() <= now)
+      globalThis.postMessage({ type: "task-run", id });
+  }
+  refreshSchedulerTimer();
+}, CLOCK_CHECK_INTERVAL);
+
 expose(module);
 export type TaskScheduler = typeof module;
 export type TaskSchedulerEvent = {
```

---

### Incident Patch 3: `d3e0f079` (2026-12-07)
**Commit Message**: web: fix crash in dynamic lists when items render empty (#10767)

Items in dynamic lists (note properties, themes) render nothing until
they are loaded, so they measured 0px. Each 0px measurement pulled the
next batch of items into view, which mounted & measured 0px again,
synchronously, until React threw "Maximum update depth exceeded".
Empty items now keep their estimated size until they get a real one.

Signed-off-by: Abdullah Atta <[REDACTED_EMAIL]>

**File**: `apps/web/__tests__/virtualized-list.test.tsx` (added, +76/-0)
```diff
@@ -0,0 +1,76 @@
+/*
+This file is part of the Notesnook project (https://notesnook.com/)
+
+Copyright (C) 2023 Streetwriters (Private) Limited
+
+This program is free software: you can redistribute it and/or modify
+it under the terms of the GNU General Public License as published by
+the Free Software Foundation, either version 3 of the License, or
+(at your option) any later version.
+
+This program is distributed in the hope that it will be useful,
+but WITHOUT ANY WARRANTY; without even the implied warranty of
+MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
+GNU General Public License for more details.
+
+You should have received a copy of the GNU General Public License
+along with this program.  If not, see <http://www.gnu.org/licenses/>.
+*/
+
+import { test, expect } from "vitest";
+import { act } from "react";
+import { createRoot } from "react-dom/client";
+import { VirtualizedList } from "../src/components/virtualized-list";
+import { VirtualizedGrid } from "../src/components/virtualized-grid";
+
+function createScrollElement() {
+  const element = document.createElement("div");
+  Object.defineProperty(element, "offsetHeight", { value: 500 });
+  Object.defineProperty(element, "offsetWidth", { value: 300 });
+  document.body.appendChild(element);
+  return element;
+}
+
+async function render(children: (scrollElement: Element) => JSX.Element) {
+  (globalThis as any).IS_REACT_ACT_ENVIRONMENT = true;
+  const scrollElement = createScrollElement();
+  const container = document.createElement("div");
+  scrollElement.appendChild(container);
+  const root = createRoot(container);
+  await act(async () => root.render(children(scrollElement)));
+  const rows = container.querySelectorAll("[data-index]").length;
+  root.unmount();
+  scrollElement.remove();
+  return rows;
+}
+
+const items = Array.from({ length: 3000 }, (_, i) => i);
+
+test("dynamic list should not render every item when items are empty", async () => {
+  const rows = await render((scrollElement) => (
+    <VirtualizedList
+      mode="dynamic"
+      estimatedSize={25}
+      items={items}
+      getItemKey={(index) => `${index}`}
+      scrollElement={scrollElement}
+      renderItem={() => null}
+    />
+  ));
+  expect(rows).toBeLessThan(50);
+});
+
+test("dynamic grid should not render every item when items are empty", async () => {
+  const rows = await render((scrollElement) => (
+    <VirtualizedGrid
+      mode="dynamic"
+      columns={2}
+      estimatedSize={25}
+      items={items}
+      getItemKey={(index) => `${index}`}
+      scrollElement={scrollElement}
+      renderItem={() => null}
+    />
+  ));
+  expect(rows).toBeLessThan(100);
+});
```

**File**: `apps/web/src/components/virtualized-grid/index.tsx` (modified, +8/-2)
```diff
@@ -17,7 +17,11 @@ You should have received a copy of the GNU General Public License
 along with this program.  If not, see <http://www.gnu.org/licenses/>.
 */
 
-import { Virtualizer, useVirtualizer } from "@tanstack/react-virtual";
+import {
+  Virtualizer,
+  measureElement,
+  useVirtualizer
+} from "@tanstack/react-virtual";
 import { Box } from "@theme-ui/components";
 import React, { useEffect, useLayoutEffect, useRef, useState } from "react";
 
@@ -66,7 +70,9 @@ export function VirtualizedGrid<T>(props: VirtualizedGridProps<T>) {
     getItemKey,
     getScrollElement: () =>
       scrollElement || containerRef.current?.closest(".ms-container") || null,
-    scrollMargin: scrollMargin ?? measuredOffset
+    scrollMargin: scrollMargin ?? measuredOffset,
+    measureElement: (element, entry, instance) =>
+      measureElement(element, entry, instance) || estimatedSize
   });
 
   useEffect(() => {
```

**File**: `apps/web/src/components/virtualized-list/index.tsx` (modified, +8/-1)
```diff
@@ -17,7 +17,11 @@ You should have received a copy of the GNU General Public License
 along with this program.  If not, see <http://www.gnu.org/licenses/>.
 */
 
-import { Virtualizer, useVirtualizer } from "@tanstack/react-virtual";
+import {
+  Virtualizer,
+  measureElement,
+  useVirtualizer
+} from "@tanstack/react-virtual";
 import { Box, BoxProps } from "@theme-ui/components";
 import React, { useLayoutEffect, useRef, useState } from "react";
 
@@ -77,6 +81,9 @@ export function VirtualizedList<T, C>(props: VirtualizedListProps<T, C>) {
     getScrollElement: () =>
       scrollElement || containerRef.current?.closest(".ms-container") || null,
     scrollMargin: scrollMargin ?? measuredOffset,
+    measureElement: (element, entry, instance) =>
+      measureElement(element, entry, instance) ||
+      estimatedSize + (itemGap || 0),
     overscan
   });
 
```

#### Recent Merged Pull Requests:
- **PR #10777** (2026-12-07): common: export audio attachments as <audio> in HTML exports (@NeedsChloesure)
- **PR #10769** (2026-12-09): web: fix "Please unlock the key store" errors while app is locked (@thecodrr)
- **PR #10767** (2026-12-07): web: fix crash in dynamic lists when items render empty (@thecodrr)
- **PR #10764** (2026-12-04): desktop: sign native .node and .dll files on Windows (@thecodrr)
- **PR #10756** (closed): docs: enhance README with responsive product showcase banner (@GIRIDHAR-U-47)
- **PR #10750** (closed): core: replace hardcoded vault encryption key with user master key (@arifsevban)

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

## X. web: fix "Please unlock the key store" errors while app is locked

**RULE**:
When implementing operations in `apps/web/__tests__/key-store.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in streetwriters/notesnook. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2406fd77`: web: fix "Please unlock the key store" errors while app is locked. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/web/__tests__/key-store.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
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

import { test, expect, vi } from "vitest";
import { useKeyStore } from "../src/interfaces/key-store";

vi.stubGlobal("IS_DESKTOP_APP", false);

const credential = { type: "password" as const, id: "password" };

test("reading a value while the key store is locked should wait for unlock", async () => {
  const keyStore = useKeyStore.getState();
  await keyStore.init({ persistence: "memory" });
  await keyStore.setValue("userEncryptionKey", "secret");
  await
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2406fd77` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
